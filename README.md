# Projet Todo App — Cloud Azure

Application web TODO conteneurisée, déployée sur Azure avec App Service, Cosmos DB, Key Vault et Blob Storage.

---

## Choix technologiques

| Couche           | Technologie                        |
| ---------------- | ---------------------------------- |
| Frontend         | Vite + TypeScript (Vanilla)        |
| Backend          | Node.js + Express 5 + TypeScript   |
| Base de données  | Azure Cosmos DB                    |
| Secrets          | Azure Key Vault + Managed Identity |
| Stockage objet   | Azure Blob Storage                 |
| Conteneurisation | Docker (multi-stage)               |
| Registre         | Azure Container Registry (ACR)     |
| Hébergement      | Azure App Service for Containers   |

---

## Schéma d'architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Azure                                │
│                                                             │
│   ┌──────────────┐        ┌──────────────────────────────┐  │
│   │  App Service │        │       App Service            │  │
│   │  todo-app-sdv│──────▶ │      todo-api-sdv            │  │
│   │  (nginx:80)  │  HTTPS │       (Express:3000)         │  │
│   └──────────────┘        └──────────┬───────────────────┘  │
│          │                           │                      │
│          │                    ┌──────┴─────────────────┐    │
│          │                    │   Managed Identity     │    │
│          │                    └─────┬──────────────────┘    │
│          │                          │                       │
│   ┌──────┴──────┐   ┌───────────┐   │  ┌────────────────┐   │
│   │     ACR     │   │ Cosmos DB │◀──┘  │   Key Vault    │   │
│   │  sdvcr2     │   │           │      │   (secrets)    │   │
│   └─────────────┘   └───────────┘      └────────────────┘   │
│                                                             │
│   ┌─────────────────────┐                                   │
│   │   Blob Storage      │                                   │
│   │   (exports JSON)    │                                   │
│   └─────────────────────┘                                   │
└─────────────────────────────────────────────────────────────┘
```

---

## Ressources Azure utilisées

| Ressource          | Nom               | Rôle                               |
| ------------------ | ----------------- | ---------------------------------- |
| Resource Group     | `eu-sdv-es`       | Conteneur de toutes les ressources |
| App Service Plan   | `todo-app-plan`   | Plan d'hébergement (Standard S1)   |
| App Service        | `todo-api-sdv`    | Héberge le backend Express         |
| App Service        | `todo-app-sdv`    | Héberge le frontend nginx          |
| Container Registry | `sdvcr2`          | Stocke les images Docker           |
| Cosmos DB          | `todo-cosmos-sdv` | Persistance des tâches             |
| Key Vault          | `eu-sdv-es-vault` | Stockage des secrets               |
| Storage Account    | `todostrsdv`      | Stockage objet (Blob)              |

---

## Démarrage local

Un fichier `todo-api/.env.example` est fourni. Pour démarrer en local :

```bash
cp todo-api/.env.example todo-api/.env
# Renseigner COSMOS_CONNECTION_STRING et BLOB_CONNECTION_STRING dans todo-api/.env
docker compose up
```

L'application sera accessible sur `http://localhost`.

---

## URLs de l'application

- **Frontend** : https://todo-app-sdv.azurewebsites.net
- **API** : https://todo-api-sdv.azurewebsites.net
- **Health check** : https://todo-api-sdv.azurewebsites.net/health
- **Export** : `POST https://todo-api-sdv.azurewebsites.net/api/export`

---

## Principales commandes Azure CLI

### Authentification

```bash
# Connexion au compte Azure
az login

# Connexion au registre de conteneurs pour pouvoir pusher des images
az acr login --name sdvcr2
```

### Resource Group

```bash
# Créer le groupe de ressources qui contient toutes les ressources du projet
az group create --name eu-sdv-es --location spaincentral
```

### Azure Container Registry (ACR)

```bash
# Créer le registre privé de conteneurs Docker
az acr create --name sdvcr2 --resource-group eu-sdv-es --sku Basic

# Activer le compte admin (credentials username/password) — remplacé ensuite par Managed Identity
az acr update --name sdvcr2 --admin-enabled true

# Récupérer les credentials admin
az acr credential show --name sdvcr2

# Récupérer l'URL du login server (ex: sdvcr2.azurecr.io)
az acr show --name sdvcr2 --query loginServer --output tsv

# Lister les images stockées dans l'ACR
az acr repository list --name sdvcr2

# Inspecter les manifests pour vérifier l'architecture (amd64 vs arm64)
az acr repository show-manifests --name sdvcr2 --repository todo-api-sdv --detail
```

### Build et push des images (Apple Silicon → linux/amd64)

Les images doivent être buildées en `linux/amd64` car Azure App Service ne supporte pas `arm64` (architecture des Mac M1/M2/M3).

```bash
# Backend — pas de build-arg nécessaire
docker buildx build \
  --platform linux/amd64 \
  -t sdvcr2.azurecr.io/todo-api-sdv:latest \
  ./todo-api \
  --push

# Frontend — VITE_API_BASE_URL est résolu au build par Vite et inliné dans le JS
# L'URL de l'API doit donc être connue avant de builder l'image
docker buildx build \
  --platform linux/amd64 \
  --build-arg VITE_API_BASE_URL=https://todo-api-sdv.azurewebsites.net/api \
  -t sdvcr2.azurecr.io/todo-app-sdv:latest \
  ./todo-app \
  --push
```

### App Service Plan

```bash
# Créer le plan d'hébergement Linux en tier Standard S1
# S1 est requis pour les deployment slots (staging/production)
# B1 (Basic) ne supporte pas les slots
az appservice plan create \
  --name todo-app-plan \
  --resource-group eu-sdv-es \
  --is-linux \
  --sku S1
```

### App Service — Création

```bash
# Créer l'App Service backend en lui associant l'image ACR
az webapp create \
  --resource-group eu-sdv-es \
  --plan todo-app-plan \
  --name todo-api-sdv \
  --container-image-name sdvcr2.azurecr.io/todo-api-sdv:latest

# Créer l'App Service frontend
az webapp create \
  --resource-group eu-sdv-es \
  --plan todo-app-plan \
  --name todo-app-sdv \
  --container-image-name sdvcr2.azurecr.io/todo-app-sdv:latest
```

### App Service — Configuration du conteneur

```bash
# Pointer l'App Service vers l'image ACR
# --docker-custom-image-name est la seule méthode qui met correctement à jour linuxFxVersion
az webapp config container set \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --docker-custom-image-name sdvcr2.azurecr.io/todo-api-sdv:latest \
  --docker-registry-server-url https://sdvcr2.azurecr.io
```

### App Service — Variables d'environnement

```bash
# Indiquer à Azure sur quel port écoute le conteneur (Express tourne sur 3000, Azure sonde le 80 par défaut)
az webapp config appsettings set \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --settings WEBSITES_PORT=3000

# Injecter la connection string Cosmos DB via référence Key Vault (valeur résolue au runtime)
az webapp config appsettings set \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --settings COSMOS_CONNECTION_STRING="@Microsoft.KeyVault(SecretUri=https://eu-sdv-es-vault.vault.azure.net/secrets/CosmosDbConnectionString/)"

# Injecter la connection string Blob Storage via référence Key Vault
az webapp config appsettings set \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --settings BLOB_CONNECTION_STRING="@Microsoft.KeyVault(SecretUri=https://eu-sdv-es-vault.vault.azure.net/secrets/BlobStorageConnectionString/)"

# Lister toutes les variables d'environnement configurées sur l'App Service
az webapp config appsettings list \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --output table
```

### Managed Identity — ACR Pull

La Managed Identity permet à l'App Service de s'authentifier auprès de l'ACR sans credentials en clair.

```bash
# Activer la system-assigned managed identity sur l'App Service
az webapp identity assign --name todo-api-sdv --resource-group eu-sdv-es

# Récupérer l'identifiant de la managed identity (principalId)
principalId=$(az webapp identity show \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --query principalId --output tsv)

# Récupérer l'ID de ressource de l'ACR
registryId=$(az acr show --name sdvcr2 --query id --output tsv)

# Assigner le rôle AcrPull : autorise l'App Service à puller des images depuis l'ACR
az role assignment create \
  --assignee-object-id $principalId \
  --assignee-principal-type ServicePrincipal \
  --scope $registryId \
  --role "AcrPull"

# Activer l'usage de la managed identity pour le pull ACR
# (--container-registry-use-managed-identity n'est pas disponible dans toutes les versions CLI)
az resource update \
  --resource-group eu-sdv-es \
  --name todo-api-sdv \
  --resource-type "Microsoft.Web/sites" \
  --set properties.siteConfig.acrUseManagedIdentityCreds=true
```

### App Service — Opérations courantes

```bash
# Redémarrer l'App Service (force le pull de la nouvelle image)
az webapp restart --name todo-api-sdv --resource-group eu-sdv-es

# Suivre les logs en temps réel (démarrage du conteneur, erreurs)
az webapp log tail --name todo-api-sdv --resource-group eu-sdv-es

# Télécharger les logs dans une archive zip
az webapp log download \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --log-file logs.zip

# Vérifier la configuration du conteneur (image, registry, etc.)
az webapp config container show --name todo-api-sdv --resource-group eu-sdv-es

# Lister toutes les webapps du resource group
az webapp list --resource-group eu-sdv-es --output table
```

### Deployment Slots (staging / production)

Le slot **staging** permet de déployer et tester une nouvelle version sans impacter la production. Un **swap** bascule staging en production en quelques secondes, sans downtime. Nécessite un plan **Standard S1** minimum.

```bash
# Créer le slot staging pour le backend
az webapp deployment slot create \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --slot staging

# Créer le slot staging pour le frontend
az webapp deployment slot create \
  --name todo-app-sdv \
  --resource-group eu-sdv-es \
  --slot staging

# Lister les slots d'un App Service
az webapp deployment slot list \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --output table

# Swap : basculer staging → production (sans downtime)
az webapp deployment slot swap \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --slot staging \
  --target-slot production
```

### Scaling manuel

```bash
# Augmenter le nombre d'instances (scale out horizontal)
az appservice plan update \
  --name todo-app-plan \
  --resource-group eu-sdv-es \
  --number-of-workers 3

# Revenir à 1 instance
az appservice plan update \
  --name todo-app-plan \
  --resource-group eu-sdv-es \
  --number-of-workers 1
```

---

## Cosmos DB

Azure Cosmos DB stocke les tâches TODO sous forme de documents JSON. Chaque tâche contient un `id`, un `title`, un état `completed` et une date `createdAt`. La connexion est établie via la chaîne de connexion stockée dans Key Vault, récupérée par l'App Service grâce à sa Managed Identity.

```bash
# Créer le compte Cosmos DB avec l'API SQL (GlobalDocumentDB) en Spain Central
az cosmosdb create \
  --name todo-cosmos-sdv \
  --resource-group eu-sdv-es \
  --kind GlobalDocumentDB \
  --locations regionName=spaincentral

# Créer la base de données logique qui regroupe les conteneurs
az cosmosdb sql database create \
  --account-name todo-cosmos-sdv \
  --resource-group eu-sdv-es \
  --name todo-db

# Créer le conteneur "todos" avec /id comme clé de partition
# La clé de partition détermine comment Cosmos DB distribue les données horizontalement
az cosmosdb sql container create \
  --account-name todo-cosmos-sdv \
  --resource-group eu-sdv-es \
  --database-name todo-db \
  --name todos \
  --partition-key-path "/id"

# Récupérer la primary connection string pour la stocker dans Key Vault
az cosmosdb keys list \
  --name todo-cosmos-sdv \
  --resource-group eu-sdv-es \
  --type connection-strings \
  --query "connectionStrings[0].connectionString" \
  --output tsv
```

---

## Key Vault

Azure Key Vault (`eu-sdv-es-vault`) stocke les secrets sensibles (connection strings). Il utilise le modèle **RBAC** (pas les access policies classiques). L'App Service y accède via sa Managed Identity — les secrets ne sont jamais exposés en clair dans la configuration.

```bash
# Stocker la connection string Cosmos DB comme secret
az keyvault secret set \
  --vault-name eu-sdv-es-vault \
  --name CosmosDbConnectionString \
  --value "<connection-string>"

# Stocker la connection string Blob Storage comme secret
az keyvault secret set \
  --vault-name eu-sdv-es-vault \
  --name BlobStorageConnectionString \
  --value "<connection-string>"

# Récupérer le principalId de la managed identity de l'App Service
principalId=$(az webapp identity show \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --query principalId --output tsv)

# Récupérer l'ID de ressource du Key Vault
kvId=$(az keyvault show \
  --name eu-sdv-es-vault \
  --resource-group eu-sdv-es \
  --query id --output tsv)

# Assigner le rôle "Key Vault Secrets User" à la managed identity
# Le vault utilise RBAC : az keyvault set-policy ne fonctionne pas ici
az role assignment create \
  --assignee-object-id $principalId \
  --assignee-principal-type ServicePrincipal \
  --scope $kvId \
  --role "Key Vault Secrets User"

# Référencer les secrets dans les app settings via la syntaxe @Microsoft.KeyVault(...)
# Azure résout automatiquement la valeur au démarrage du conteneur
az webapp config appsettings set \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --settings \
    COSMOS_CONNECTION_STRING="@Microsoft.KeyVault(SecretUri=https://eu-sdv-es-vault.vault.azure.net/secrets/CosmosDbConnectionString/)" \
    BLOB_CONNECTION_STRING="@Microsoft.KeyVault(SecretUri=https://eu-sdv-es-vault.vault.azure.net/secrets/BlobStorageConnectionString/)"

# Vérifier les app settings (les valeurs KV references apparaissent masquées)
az webapp config appsettings list \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --output table
```

---

## Blob Storage

Azure Blob Storage stocke les exports JSON des tâches. La route `POST /api/export` génère un fichier `todos-<timestamp>.json` et l'upload dans le conteneur `uploads`. L'URL publique du fichier est retournée au frontend.

```bash
# Créer le Storage Account avec redondance locale (LRS = le moins cher)
az storage account create \
  --name todostrsdv \
  --resource-group eu-sdv-es \
  --sku Standard_LRS \
  --location spaincentral

# Activer l'accès public sur le Storage Account
# (désactivé par défaut sur les nouveaux comptes Azure)
az storage account update \
  --name todostrsdv \
  --resource-group eu-sdv-es \
  --allow-blob-public-access true

# Créer le conteneur "uploads" avec accès public en lecture sur les blobs
# Utiliser --connection-string pour contourner les problèmes d'authentification CLI
az storage container create \
  --name uploads \
  --connection-string "<connection-string>" \
  --public-access blob

# Récupérer la connection string pour la stocker dans Key Vault
az storage account show-connection-string \
  --name todostrsdv \
  --resource-group eu-sdv-es \
  --output tsv

# Lister les conteneurs existants
az storage container list \
  --connection-string "<connection-string>" \
  --output table
```

---

## Limites rencontrées

- **Architecture ARM64** : les images buildées sur Apple Silicon (M1/M2/M3) sont en `arm64`. Azure App Service n'accepte que `amd64`. Solution : utiliser `docker buildx build --platform linux/amd64`.
- **VITE_API_BASE_URL** : les variables Vite sont résolues au build. L'URL de l'API doit être connue avant de builder l'image frontend.
- **Propagation des rôles** : l'attribution d'un rôle Azure RBAC peut prendre 1 à 5 minutes avant d'être effective.
- **nginx.conf** : le bloc `proxy_pass http://todo-api:3000` fonctionne en Docker Compose mais empêche nginx de démarrer sur Azure (hostname non résolvable). En production, l'URL de l'API est baked dans le JS, le proxy nginx est inutile.
- **Key Vault RBAC** : le vault `eu-sdv-es-vault` utilise le modèle RBAC. `az keyvault set-policy` échoue avec `PublicAccessNotPermitted`. Il faut utiliser `az role assignment create --role "Key Vault Secrets User"`.
- **Blob public access** : les nouveaux Storage Accounts Azure ont l'accès public désactivé par défaut. Il faut d'abord activer `--allow-blob-public-access true` sur le compte avant de créer un conteneur avec `--public-access blob`.
- **Deployment slots** : nécessitent un plan **Standard S1** minimum. Le plan Basic (B1) ne les supporte pas.
