# Projet Todo App — Cloud Azure

Application web TODO conteneurisée, déployée sur Azure avec App Service, Cosmos DB, Key Vault et Blob Storage.

---

## Choix technologiques

| Couche | Technologie |
|---|---|
| Frontend | Vite + TypeScript (Vanilla) |
| Backend | Node.js + Express 5 + TypeScript |
| Base de données | Azure Cosmos DB |
| Secrets | Azure Key Vault + Managed Identity |
| Stockage objet | Azure Blob Storage |
| Conteneurisation | Docker (multi-stage) |
| Registre | Azure Container Registry (ACR) |
| Hébergement | Azure App Service for Containers |

---

## Schéma d'architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Azure                                 │
│                                                              │
│   ┌──────────────┐        ┌──────────────────────────────┐  │
│   │  App Service │        │       App Service            │  │
│   │  todo-app-sdv│──────▶│       todo-api-sdv           │  │
│   │  (nginx:80)  │  HTTPS │       (Express:3000)         │  │
│   └──────────────┘        └──────────┬───────────────────┘  │
│          │                           │                       │
│          │                    ┌──────┴──────────────────┐   │
│          │                    │   Managed Identity       │   │
│          │                    └──────┬──────────────────┘   │
│          │                           │                       │
│   ┌──────┴──────┐   ┌───────────┐   │  ┌────────────────┐  │
│   │     ACR     │   │ Cosmos DB │◀──┘  │   Key Vault    │  │
│   │  sdvcr2     │   │           │      │   (secrets)    │  │
│   └─────────────┘   └───────────┘      └────────────────┘  │
│                                                              │
│   ┌─────────────────────┐                                    │
│   │   Blob Storage      │                                    │
│   │   (fichiers/export) │                                    │
│   └─────────────────────┘                                    │
└─────────────────────────────────────────────────────────────┘
```

---

## Ressources Azure utilisées

| Ressource | Nom | Rôle |
|---|---|---|
| Resource Group | `eu-sdv-es` | Conteneur de toutes les ressources |
| App Service Plan | `todo-app-plan` | Plan d'hébergement (Standard) |
| App Service | `todo-api-sdv` | Héberge le backend Express |
| App Service | `todo-app-sdv` | Héberge le frontend nginx |
| Container Registry | `sdvcr2` | Stocke les images Docker |
| Cosmos DB | — | Persistance des tâches |
| Key Vault | — | Stockage des secrets |
| Storage Account | — | Stockage objet (Blob) |

---

## URLs de l'application

- **Frontend** : https://todo-app-sdv.azurewebsites.net
- **API** : https://todo-api-sdv.azurewebsites.net
- **Health check** : https://todo-api-sdv.azurewebsites.net/health

---

## Principales commandes Azure CLI

### Authentification
```bash
az login
az acr login --name sdvcr2
```

### Resource Group
```bash
az group create --name eu-sdv-es --location spaincentral
```

### Azure Container Registry (ACR)
```bash
# Créer l'ACR
az acr create --name sdvcr2 --resource-group eu-sdv-es --sku Basic

# Activer le compte admin
az acr update --name sdvcr2 --admin-enabled true

# Récupérer les credentials
az acr credential show --name sdvcr2

# Récupérer le login server
az acr show --name sdvcr2 --query loginServer --output tsv

# Lister les images
az acr repository list --name sdvcr2

# Inspecter les manifests (architecture)
az acr repository show-manifests --name sdvcr2 --repository todo-api-sdv --detail
```

### Build et push des images (Apple Silicon → linux/amd64)
```bash
# API
docker buildx build \
  --platform linux/amd64 \
  -t sdvcr2.azurecr.io/todo-api-sdv:latest \
  ./todo-api \
  --push

# Frontend (VITE_API_BASE_URL baked au build)
docker buildx build \
  --platform linux/amd64 \
  --build-arg VITE_API_BASE_URL=https://todo-api-sdv.azurewebsites.net/api \
  -t sdvcr2.azurecr.io/todo-app-sdv:latest \
  ./todo-app \
  --push
```

### App Service Plan
```bash
az appservice plan create \
  --name todo-app-plan \
  --resource-group eu-sdv-es \
  --is-linux \
  --sku B1
```

### App Service — Création
```bash
az webapp create \
  --resource-group eu-sdv-es \
  --plan todo-app-plan \
  --name todo-api-sdv \
  --container-image-name sdvcr2.azurecr.io/todo-api-sdv:latest
```

### App Service — Configuration du conteneur
```bash
az webapp config container set \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --docker-custom-image-name sdvcr2.azurecr.io/todo-api-sdv:latest \
  --docker-registry-server-url https://sdvcr2.azurecr.io \
  --docker-registry-server-user sdvcr2 \
  --docker-registry-server-password "<password>"
```

### App Service — Variables d'environnement
```bash
# Port Express
az webapp config appsettings set \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --settings WEBSITES_PORT=3000

# Lister les variables
az webapp config appsettings list \
  --name todo-api-sdv \
  --resource-group eu-sdv-es
```

### Managed Identity — ACR Pull
```bash
# Activer la managed identity
az webapp identity assign --name todo-api-sdv --resource-group eu-sdv-es

# Récupérer le principalId
principalId=$(az webapp identity show \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --query principalId --output tsv)

# Récupérer l'ID de l'ACR
registryId=$(az acr show --name sdvcr2 --query id --output tsv)

# Assigner le rôle AcrPull
az role assignment create \
  --assignee-object-id $principalId \
  --assignee-principal-type ServicePrincipal \
  --scope $registryId \
  --role "AcrPull"

# Activer l'usage de la managed identity pour ACR
az resource update \
  --resource-group eu-sdv-es \
  --name todo-api-sdv \
  --resource-type "Microsoft.Web/sites" \
  --set properties.siteConfig.acrUseManagedIdentityCreds=true
```

### App Service — Opérations courantes
```bash
# Redémarrer
az webapp restart --name todo-api-sdv --resource-group eu-sdv-es

# Logs en temps réel
az webapp log tail --name todo-api-sdv --resource-group eu-sdv-es

# Télécharger les logs
az webapp log download \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --log-file logs.zip

# Voir la config du conteneur
az webapp config container show --name todo-api-sdv --resource-group eu-sdv-es

# Lister les webapps
az webapp list --resource-group eu-sdv-es --output table
```

### Deployment slot (staging)
```bash
# Créer le slot staging
az webapp deployment slot create \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --slot staging

# Lister les slots
az webapp deployment slot list \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --output table

# Swap staging → production
az webapp deployment slot swap \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --slot staging \
  --target-slot production
```

### Scaling manuel
```bash
# Augmenter le nombre d'instances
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
# Créer le compte Cosmos DB (API SQL, région Spain Central)
az cosmosdb create \
  --name todo-cosmos-sdv \
  --resource-group eu-sdv-es \
  --kind GlobalDocumentDB \
  --locations regionName=spaincentral

# Créer la base de données
az cosmosdb sql database create \
  --account-name todo-cosmos-sdv \
  --resource-group eu-sdv-es \
  --name todo-db

# Créer le conteneur (partition key = /id)
az cosmosdb sql container create \
  --account-name todo-cosmos-sdv \
  --resource-group eu-sdv-es \
  --database-name todo-db \
  --name todos \
  --partition-key-path "/id"

# Récupérer la connection string
az cosmosdb keys list \
  --name todo-cosmos-sdv \
  --resource-group eu-sdv-es \
  --type connection-strings \
  --query "connectionStrings[0].connectionString" \
  --output tsv
```

---

## Key Vault

Azure Key Vault (`eu-sdv-es-vault`) stocke les secrets sensibles. Il utilise le modèle **RBAC** (pas les access policies). L'App Service y accède via sa Managed Identity sans jamais manipuler de secret en clair.

```bash
# Stocker la connection string Cosmos DB
az keyvault secret set \
  --vault-name eu-sdv-es-vault \
  --name CosmosDbConnectionString \
  --value "<connection-string>"

# Récupérer le principalId de la managed identity de l'App Service
principalId=$(az webapp identity show \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --query principalId --output tsv)

# Récupérer l'ID du Key Vault
kvId=$(az keyvault show \
  --name eu-sdv-es-vault \
  --resource-group eu-sdv-es \
  --query id --output tsv)

# Assigner le rôle "Key Vault Secrets User" à la managed identity
# (le vault utilise RBAC, pas set-policy)
az role assignment create \
  --assignee-object-id $principalId \
  --assignee-principal-type ServicePrincipal \
  --scope $kvId \
  --role "Key Vault Secrets User"

# Injecter la référence Key Vault comme variable d'env dans l'App Service
# Azure résout la valeur au runtime — le secret n'est jamais exposé en clair
az webapp config appsettings set \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --settings COSMOS_CONNECTION_STRING="@Microsoft.KeyVault(SecretUri=https://eu-sdv-es-vault.vault.azure.net/secrets/CosmosDbConnectionString/)"

# Vérifier les app settings
az webapp config appsettings list \
  --name todo-api-sdv \
  --resource-group eu-sdv-es \
  --output table
```

---

## Blob Storage

Azure Blob Storage est utilisé pour stocker des fichiers associés aux tâches (exports JSON, pièces jointes). Les blobs sont accessibles via URL publique et un cycle de vie peut être configuré pour supprimer automatiquement les fichiers anciens.

```bash
# Créer le Storage Account
az storage account create \
  --name todostrsdv \
  --resource-group eu-sdv-es \
  --sku Standard_LRS

# Créer le conteneur Blob
az storage container create \
  --name uploads \
  --account-name todostrsdv \
  --public-access blob
```

---

## Deployment Slots

Le slot **staging** permet de déployer et tester une nouvelle version de l'application sans impacter la production. Une fois validé, un **swap** bascule staging en production en quelques secondes, sans downtime.

---

## Limites rencontrées

- **Architecture ARM64** : les images buildées sur Apple Silicon (M1/M2/M3) sont en `arm64`. Azure App Service n'accepte que `amd64`. Solution : utiliser `docker buildx build --platform linux/amd64`.
- **VITE_API_BASE_URL** : les variables Vite sont résolues au build. L'URL de l'API doit être connue avant de builder l'image frontend.
- **Propagation des rôles** : l'attribution d'un rôle Azure RBAC peut prendre 1 à 5 minutes avant d'être effective.
- **nginx.conf** : le bloc `proxy_pass http://todo-api:3000` fonctionne en Docker Compose mais empêche nginx de démarrer sur Azure (hostname non résolvable). En production, l'URL de l'API est baked dans le JS, le proxy nginx est inutile.
