# FileConnect Inbound - Refactored Production-Ready (Complete)

## What you get
- Complete Maven Azure Functions Java project (JDK 17)
- Decoupled architecture (Trigger -> Usecase -> Ports -> Adapters)
- Production-safe client reuse:
  - Singleton CosmosClient
  - Singleton BlobServiceClient
  - Singleton SMBClient (connections/sessions per request)
  - SMB InputStream wrapper closes SMB handles to prevent leaks

## How to run locally
1) Copy your real values into `local.settings.json`
2) From project root:
   - mvn clean package
   - mvn azure-functions:run
3) Invoke HTTP POST:
   - Function name: File_Connect_Inbound_API_GoAnywhere
   - Body JSON: { "filePath":"//host/share/folder", "fileName":"x.csv", "checksum":"abc" }

## Settings
Required:
- AzureWebJobsStorage
- CosmosDBConnection
- SMB_USERNAME
- SMB_PASSWORD

Optional:
- SMB_DOMAIN (default: ukpn)
- BLOB_CONTAINER_NAME (default: imibcosmospoc)
- ARCHIVE_BASE_PATH (default: DTC_File/Archive)
- COSMOS_DB_NAME (default: DevelopmentDB)
- COSMOS_SOURCE_CONTAINER (default: SourceConfig)
- COSMOS_AUDIT_CONTAINER (default: imibcosmospoc)
- SOURCE_CONFIG_ID (default: sources-config-1)


## Integration tests (Azurite + Cosmos Emulator)

These are optional and will be **auto-skipped** unless you set the required env vars.

### 1) Start Azurite (Blob)
Example (Docker):
- docker run -p 10000:10000 -p 10001:10001 -p 10002:10002 mcr.microsoft.com/azure-storage/azurite

Set env var (Windows/PowerShell):
- $env:AZURITE_STORAGE_CONNECTION_STRING="UseDevelopmentStorage=true"

### 2) Start Cosmos DB Emulator
Start the Cosmos Emulator locally and set:
- COSMOS_EMULATOR_CONNECTION_STRING="AccountEndpoint=https://localhost:8081/;AccountKey=...;"

### 3) Run integration tests
- mvn -DskipTests=false verify

Integration tests are named `*IT.java` and run in the Failsafe phase.

## Burst simulation (1000 requests)
This is also an integration test. It requires your function host to be running locally.

1) Start function:
- mvn azure-functions:run

2) Set:
- FUNCTION_BASE_URL="http://localhost:7071"
- FUNCTION_ROUTE="/api/File_Connect_Inbound_API_GoAnywhere"
- FUNCTION_CODE="<your function key>"   (optional if using admin/anonymous locally)

3) Run:
- mvn verify -Dtest=* -DfailIfNoTests=false

Tune:
- BURST_COUNT (default 1000)
- BURST_CONCURRENCY (default 50)
