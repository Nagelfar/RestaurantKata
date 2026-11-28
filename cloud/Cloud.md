# Cloud Workshop

The goal is to experiment with Azure, deploy a small HTTP function, and then run a version of the Restaurant Kata in the cloud.

Follow these milestones:

1. Invoke an HTTP function and observe successful, slow, and failing requests.
2. Build and deploy **only the customer app** to learn how container deployment works.
3. Connect your implemented services (or prepared mocks) and complete a restaurant visit.

The repository includes the customer app, service contracts in [`services`](../services), and starting points in [`templates`](../templates/Readme.md). It does **not** include complete implementations of the other actors. Before milestone 3, implement them as described in the [Kata](../README.md), or ask your instructor for deployable mocks. The local Compose mock setup mounts specification files from your laptop; those files must be packaged into an image before those mocks can run in Azure.

## Azure in a nutshell

| Term | Meaning in this workshop |
| --- | --- |
| Subscription | The account boundary for billing, credits, quotas, and access permissions. |
| Resource group | A named collection of resources that we can delete together after the workshop. |
| Region | The Azure location hosting a resource; availability depends on your subscription and service. |
| Function App | A host for your HTTP function; its hosting plan controls execution and pricing. |
| Container registry (ACR) | A private store for the container images you build. |
| Container Apps environment | A shared networking and hosting boundary for the restaurant apps. |
| Container App | One deployed service, with its image, configuration, ingress, and replicas. |
| Managed identity | An Azure identity that lets an app pull private images without storing a registry password. |

```text
Your Azure subscription
├── restaurant-functions-<your suffix>
│   └── Function App + its storage and monitoring resources
└── restaurant-kata-<your suffix>
    ├── Private container registry ← images pushed from your laptop
    ├── Managed identity → permission to pull registry images
    └── Container Apps environment
        ├── Customer app ← HTTPS requests from your browser
        └── Internal actor apps ← requests from the customer and other actors
```

## Costs and safe experimentation

- [Azure for Students](https://azure.microsoft.com/en-us/free/students/) has eligibility rules and limited credits; it is not unlimited free hosting. Check your subscription's remaining credit before starting.
- Check [Functions pricing](https://azure.microsoft.com/en-us/pricing/details/functions/), [Container Apps pricing](https://azure.microsoft.com/en-us/pricing/details/container-apps/), and [ACR pricing](https://azure.microsoft.com/en-us/pricing/details/container-registry/). Consumption allowances depend on the plan and subscription. A Basic registry has an ongoing cost; storage, monitoring/log ingestion, and network traffic can also incur charges.
- Create a small [budget alert](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets) if your subscription supports it. **An alert is not a spending cap and does not stop resources.**
- Only load-test your own workshop endpoint, with small request counts and concurrency. Stop the test when unexpected errors or costs appear.
- Use fictional data. Do not put credentials or function URLs containing `code=` keys in Git, screenshots, shared chat, or logs. Internal ingress limits exposure but does not replace application authentication.
- Keep all workshop resources in the two dedicated resource groups and complete [Cleanup](#cleanup), even if an exercise fails.

## Prerequisites

- Have an Azure subscription available and access to the [Azure Portal](https://portal.azure.com/). Ask your instructor which subscription and region to use.
- You need permission to create resources and register resource providers. The identity setup also needs permission to assign Azure roles (for example, Owner or an appropriate role-assignment administrator); **Contributor alone cannot assign roles**. Ask your instructor to perform that step if necessary.
- Install and start [Docker Desktop](https://www.docker.com/products/docker-desktop/) with Linux containers and Buildx. These commands use Docker; [Podman](https://podman-desktop.io) users must adapt the build and login commands.
- Install a current Azure CLI: [Windows](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows), [macOS](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-macos) (`brew install azure-cli`), or [Linux](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-linux).
- Use `curl` or [Bruno](https://www.usebruno.com) to call HTTP APIs. `hey` is optional.

**Shell convention:** all command blocks below use Bash (macOS/Linux, or WSL on Windows). PowerShell users can use the portal route or open Bash; variable assignment and line continuations differ in PowerShell. Run container builds from the repository root, with these variables available in the same terminal.

```bash
az version
docker version
docker buildx version
az login
az account list --output table
read -r -p "Subscription ID to use: " SUBSCRIPTION_ID
az account set --subscription "$SUBSCRIPTION_ID"
az account show --query '{name:name,id:id}' --output table
```

Choose a suffix that is unique across the class (and globally for the registry). Replace the example below before provisioning. Any placeholder like `<your suffix>` means the value **without angle brackets**; pasted angle brackets are shell redirection operators, not valid names.

```bash
SUFFIX=student4827
LOCATION=germanywestcentral
FUNCTION_RG="restaurant-functions-$SUFFIX"
APP_RG="restaurant-kata-$SUFFIX"
ACR_NAME="restaurant$SUFFIX"
ENV_NAME=restaurant-environment
IDENTITY_NAME=restaurant-pull
CUSTOMER_APP=customer-app
```

Registry names must be globally unique, 5–50 characters, and alphanumeric (use lowercase here). Storage account names must be globally unique, 3–24 lowercase letters/digits; Function App names also need global uniqueness. Container App names use lowercase letters, digits, and hyphens, start with a letter, end with a letter/digit, have no consecutive hyphens, and are at most 32 characters. See [Azure naming rules](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-name-rules) for other resource types.

Use **Germany West Central** (`germanywestcentral`) consistently in both routes. If your subscription or hosting plan cannot use it, choose an instructor-approved supported region and change `LOCATION` **before** creating resources; select that same region in the portal. Screenshots are illustrative: names, labels, runtime versions, and available plans can differ.

**Checkpoint:** the selected subscription is correct, Docker reports a running server, and you understand which two groups you will delete. A successful login alone does not confirm deployment permissions or regional quota.

## Play around with Azure Functions

First we will try out [Azure Functions](https://learn.microsoft.com/en-gb/azure/azure-functions/) as a runtime for simple HTTP services.
Azure Functions provides a managed runtime for small event-driven workloads. Consumption-based plans can scale down when idle, but execution, storage, and observability costs still need checking. We will use its logging and monitoring to connect HTTP responses to server-side behavior.

### Creating Function via the UI

Portal editing is **not available for every hosting plan, OS, runtime, or deployment method**. For the portal exercise, look for **Windows, Consumption, Node.js** with a supported runtime version, then confirm that creating an HTTP trigger and editing `Code + Test` are available. Do not assume that Flex Consumption or a Linux deployment provides the same editor.

If that combination is unavailable, or the editor is read-only, use the [JavaScript first-function guide](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-azure-developer-cli?pivots=programming-language-javascript) to develop locally and deploy instead. Keep the same HTTP experiments, but edit and redeploy locally after each change. Do not change to a paid dedicated plan just to match a screenshot.

Check [portal development limitations](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings) and [supported Node.js versions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node) before the session. The older screenshots below are navigation aids, not a guarantee of current portal compatibility.

![Create Consumption Function App](functions_create_consumption.png)

Create a **Function App** in the resource group named by `FUNCTION_RG`, in your chosen `LOCATION`, using the supported `Node.js` runtime stack. The HTTP function itself is created inside that app later.

![Create functions in new resource group](functions_create_app.png)

Review the plan and estimated costs before clicking **Create**. Keep the Function App's required storage account and Application Insights resources in `FUNCTION_RG` too; enable Application Insights for the experiments. Deployment can take several minutes.

**Checkpoint:** the deployment reports success and the Function App appears in `FUNCTION_RG`. If it fails, open the resource group's **Deployments** entry and inspect the error before retrying.

#### Helpful tools to use functions

In order to invoke Azure functions from your machine you will need a tool to call an HTTP API.
Take your preferred tool or pick one (or several) from the the following list:

1. `curl` to inspect an HTTP response and measure latency. On Windows outside Bash, use `curl.exe` to avoid shell aliases.
2. [Bruno](https://www.usebruno.com) if you prefer a UI-based API client.
3. Optional: [hey](https://github.com/rakyll/hey) (`brew install hey` on macOS) for a bounded load test. Start with **20 requests and concurrency 2**, not an open-ended test.

#### Review and use the default function endpoint

Inside the Function App, create an **HTTP trigger** through the portal if supported. Choose **Function** authorization rather than Anonymous for this exercise. A function key is a shared secret, not individual user authentication.

![Setup your editor](functions_homescreen_azure_template.png)

Use **Test/Run** and **Get function URL** to test the function. Supply the name/query or JSON body expected by the generated template. Template code differs between Node.js programming models; follow the code generated for your app.

![Run functions](functions_details_run.png)

Read the URL into a variable without adding the key to shell history. This still exposes it to local process arguments during requests: use only a trusted workshop machine, and rotate the key if it is shared accidentally.

```bash
read -r -s -p "Paste the function URL (including its key): " FUNCTION_URL
printf '\n'
curl --max-time 15 -i "$FUNCTION_URL"
curl --max-time 15 -sS -o /dev/null \
    -w 'status=%{http_code} total_seconds=%{time_total}\n' "$FUNCTION_URL"
# Optional: only run if hey is installed.
hey -n 20 -c 2 -t 15 "$FUNCTION_URL"
```

Keep the URL quoted: it can contain `&` characters. Do not enable shell tracing (`set -x`) or export/share API-client collections containing the key.

**Assignment A — establish a baseline**
1. Identify how the default code reads input and produces its HTTP response.
2. Invoke it in the portal and from your laptop; record the status, response body, and latency.
3. Repeat a request a few times, then run the bounded load test if available.
4. Find the corresponding invocations, failures, and execution durations in **Invocations**, **Metrics**, or Application Insights. Check the time range; telemetry may take several minutes to arrive.

For each assignment, keep a small results table (without URLs or keys):

| Experiment | Requests / concurrency | HTTP statuses | Client latency | Server duration / failures | Explanation |
| --- | --- | --- | --- | --- | --- |
| Baseline / error / delay / random | | | | | |

**Checkpoint:** a valid baseline request succeeds, and you can locate its telemetry. Do not introduce failures until you can distinguish client results from server observations.

#### Modify the default function endpoint

Use `Code + Test` where supported, or your local editor and deployment route. Save a copy of the working handler before changing it. Restore the baseline between assignments so that each experiment changes only one behavior.

**Assignment B**
1. Throw an error inside the handler (hint: `throw new Error("Workshop failure");`).
2. Invoke it and compare status codes, response bodies, and failure telemetry to the baseline. Does the platform return an HTTP 500? Where is the exception visible?

**Assignment C**
1. Add a two-second asynchronous delay inside an async handler (hint: `await new Promise(r => setTimeout(r, 2000));`).
2. Compare client latency and server execution duration with the baseline. Does a slow request necessarily fail? What happens if the client's timeout is shorter than the delay?

**Assignment D**
1. Use `Math.random()` to choose between a normal response, a two-second delay, and an error. Record your chosen probabilities.
2. Repeat the same bounded test. Compare the distribution of statuses and latencies, not just the average. A small sample need not match the probabilities exactly.
3. Reflect: why might the first request after inactivity be slower (cold start)? How do client/network overhead and server duration differ? Can you see replica/instance changes, or is this test too small to draw conclusions about scaling?

Restore the successful handler and remove the URL from your terminal with `unset FUNCTION_URL`.

## Execute the Kata in the cloud

We will deploy the first version (optionally the second version) using [Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/overview), which hosts container images.

Choose the portal or CLI provisioning route; they describe the **same resources**, so do not create duplicates. Image building still happens on your laptop. Keep all actors in the **same Container Apps environment** so internal HTTP ingress can connect them.

### Ports, endpoints, and configuration

The following ports are a workshop convention based on the Node Compose setup, not a guarantee about your implementation. Configure each listener explicitly: Node services typically use `PORT`, and .NET services use `ASPNETCORE_URLS=http://+:<port>`. Listen on all interfaces, not just `localhost`. The ingress target port must match the real listener; `EXPOSE` in a Dockerfile does not configure it.

| Actor / app name | Target port | HTTP ingress | Outgoing endpoint variables |
| --- | --- | --- | --- |
| Customer / `customer-app` | 8080 | External (browser and Delivery callbacks) | `APIs__GuestExperience`, `APIs__TableService`, `APIs__Billing` |
| Guest Experience / `guestexperience` | 8081 | Internal | `API_FOODPREPERATION` |
| Table Service / `tableservice` | 8082 | Internal | `API_DELIVERY`, `API_FOODPREPERATION` |
| Billing / `billing` | 8083 | Internal | `API_GUEST_EXPERIENCE` |
| Delivery / `delivery` | 8084 | Internal | `API_CUSTOMER`, `API_BILLING` |
| Food Preparation / `foodpreparation` | 8085 | Internal | `API_DELIVERY` |

The customer variables are implemented in this repository and default to `null` in `customer/appsettings.json`. The actor variables above are **examples from `docker-compose.node.yml`**: your implementations must read them, or you must substitute your own configuration names. `API_FOODPREPERATION` preserves the spelling in that Compose file. Templates alone do not implement these actor contracts or variables.

Use each app's **actual ingress FQDN**, retrieved from Azure, as its endpoint. For the customer's .NET HTTP clients, use an absolute URL with a scheme and trailing slash, such as `https://<actual guestexperience FQDN>/`. Do not use laptop `localhost`, Compose hostnames, or published host ports. Other actors must use the URL format expected by their code; check whether it accepts a full URL rather than copying the Compose values blindly.

HTTP ingress exposes HTTPS on the standard port and forwards traffic to the target port inside the container. An internal app's URL is reachable from apps in its environment, **not directly from your laptop**. Only enable external ingress where an outside client truly needs it; the customer is the public entry point here. These demo endpoints are not production-ready authentication.

### Prepare everything for the images

Create a private registry for the images. Leave the registry admin user disabled: your Azure login pushes images, and the managed identity pulls them.

#### Using the UI

Search for 'Container Registry' and create a new one.

- Create the resource group named by `APP_RG`.
- Use the unique registry name in `ACR_NAME`, and the region in `LOCATION`.
- Choose **Basic** pricing and **RBAC Registry Permissions** as the registry's role-assignment permissions mode. The `AcrPull` instructions below assume this mode, not the ABAC repository-permissions mode.
- Keep the admin user disabled. For this introductory exercise, allow the public registry endpoint with authenticated access; private endpoints require additional networking.

![Container Registry Dialog](container_registry.png)

#### Using CLI

```bash
az extension add --name containerapp --upgrade
az provider register --namespace Microsoft.ContainerRegistry --wait
az provider register --namespace Microsoft.App --wait
az provider register --namespace Microsoft.OperationalInsights --wait
az provider register --namespace Microsoft.ManagedIdentity --wait

az group create --name "$APP_RG" --location "$LOCATION"
az acr create --name "$ACR_NAME" --resource-group "$APP_RG" \
    --location "$LOCATION" --sku Basic --role-assignment-mode rbac
ACR_SERVER=$(az acr show --name "$ACR_NAME" --resource-group "$APP_RG" \
    --query loginServer --output tsv)
az acr login --name "$ACR_NAME"
```

Portal users also run the `ACR_SERVER` lookup and login commands before building. Use the returned login server rather than assuming its hostname.

**Checkpoint:** the registry exists in `APP_RG`, and `az acr login` succeeds. Your human account needs image-push permissions; assigning `AcrPull` to the app identity does not grant your account push access. Ask the instructor for the appropriate registry-scoped access rather than enabling admin passwords.

### Build and Push Images to the registry

Container Apps requires Linux images compatible with **`linux/amd64`**; do not push an ARM64-only image from an Apple Silicon laptop. A multi-platform image is optional, but must include AMD64. See the [container requirements](https://learn.microsoft.com/en-us/azure/container-apps/containers).

From the repository root:

```bash
docker buildx inspect --bootstrap
# If your existing builder cannot build AMD64, create a Docker-container builder:
# docker buildx create --driver docker-container --use

IMAGE_TAG=workshop1
CUSTOMER_IMAGE="$ACR_SERVER/restaurant/restaurant-customer:$IMAGE_TAG"
docker buildx build --platform linux/amd64 \
    --tag "$CUSTOMER_IMAGE" --push ./customer
az acr repository show-tags --name "$ACR_NAME" \
    --repository restaurant/restaurant-customer --output table
```

Use a new tag when rebuilding (for example `workshop2`) and update the app's image explicitly; a pushed tag alone does not redeploy the app.

**Checkpoint:** the build succeeds and the tag appears in the registry. For milestone 2, stop here with the customer image. For milestone 3, repeat the build for each implemented actor with its own Dockerfile/build context. For example, **only after** you have created `services/GuestExperience`:

```bash
docker buildx build --platform linux/amd64 \
    --tag "$ACR_SERVER/restaurant/restaurant-guestexperience:$IMAGE_TAG" \
    --push ./services/GuestExperience
```

Repeat for `tableservice`, `billing`, `delivery`, and `foodpreparation`, using the actual folders in your solution. Contract YAML files alone are not runnable container images.


#### Verify images work locally

Pull and run the customer image with its listener explicitly set:

```bash
docker pull --platform linux/amd64 "$CUSTOMER_IMAGE"
docker run --rm --platform linux/amd64 -p 8080:8080 \
    -e ASPNETCORE_URLS=http://+:8080 "$CUSTOMER_IMAGE"
```

Open <http://localhost:8080> in your browser; press `Ctrl+C` to stop the container. AMD64 emulation on ARM laptops may be slower. If port 8080 is occupied, map `8086:8080` and browse port 8086.

**Checkpoint:** startup logs show a listener on port 8080 and the landing page loads. **Retrieving a menu, ordering, and billing will not work yet** because the actor endpoints are unset. This is the expected customer-only milestone, not a complete restaurant test.

![Container on Registry Dialog](container_on_registry.png)

### Prepare the Container App to run our images

Create the environment and registry-pull identity, then deploy the customer. Unlike Azure Functions, these ordinary Container Apps do **not** need a runtime storage account or a `Storage Blob Data Owner` role. Any future persistence requirement is a separate exercise.

#### Using the UI

1. In `APP_RG`, create a **user-assigned managed identity** named `IDENTITY_NAME` in `LOCATION`.
2. In the registry's **Access control (IAM)**, assign **AcrPull** to that identity, scoped to this registry.
3. Confirm the registry allows ARM-audience authentication for managed-identity pulls (see the CLI setting below).
4. Create the customer app named `customer-app` in `APP_RG` and `LOCATION`. Create/select the environment named `ENV_NAME` with workload profiles and use its **Consumption** profile.

![Create a Container App](container_app_create.png)

Select the customer image and tag from your registry. Attach the user-assigned identity to the app and select it for registry authentication; do not paste registry passwords. If the creation wizard does not expose identity-based image pulls, use the CLI route below rather than enabling the admin user.

![Configure Customer App](container_app_container.png)

Enable external **HTTP ingress**, target port **8080**, with insecure HTTP access disabled. Set `ASPNETCORE_URLS` to `http://+:8080`. HTTPS terminates at Azure ingress; the container itself listens on HTTP.

![Enable Public Ingress](container_app_ingress.png)

For this in-memory Kata, use **one replica** (minimum 1, maximum 1) for each app while testing. This incurs idle compute charges, but avoids scale-to-zero cold starts and inconsistent state across replicas. Restarts and new revisions still lose in-memory data; this is not durable storage or a production scaling strategy.

**Checkpoint:** the active revision is healthy, and the customer app's HTTPS URL shows the landing page. Menu actions still need the other actors.

For milestone 3, create the actor apps in the **same environment**, using the ports and internal ingress from the table. Set their listener variables too. After deploying all actors, use **Containers / Edit and deploy** (labels may differ) to add outgoing endpoint variables, creating a new revision:

![Setting Environment Variables](functions_environment_variables.png)

Use the endpoint wiring and end-to-end checkpoint below for either provisioning route.

#### Using the CLI

Follow the [managed-identity image-pull guide](https://learn.microsoft.com/en-us/azure/container-apps/managed-identity-image-pull), not the guide for hosting Azure Functions on Container Apps.

```bash
az containerapp env create --name "$ENV_NAME" --resource-group "$APP_RG" \
    --enable-workload-profiles --location "$LOCATION"

az identity create --name "$IDENTITY_NAME" --resource-group "$APP_RG" \
    --location "$LOCATION"
PRINCIPAL_ID=$(az identity show --name "$IDENTITY_NAME" \
    --resource-group "$APP_RG" --query principalId --output tsv)
UAMI_RESOURCE_ID=$(az identity show --name "$IDENTITY_NAME" \
    --resource-group "$APP_RG" --query id --output tsv)
ACR_ID=$(az acr show --name "$ACR_NAME" --resource-group "$APP_RG" \
    --query id --output tsv)
az role assignment create --assignee-object-id "$PRINCIPAL_ID" \
    --assignee-principal-type ServicePrincipal --role AcrPull --scope "$ACR_ID"
az acr config authentication-as-arm update --registry "$ACR_NAME" --status enabled
```

**Checkpoint:** the environment and identity exist, and the registry-scoped role assignment succeeds. Role propagation can take several minutes; if pulling fails immediately, inspect the error and allow time before retrying. ABAC-enabled registries need different repository roles; use the RBAC mode chosen above for this workshop.

Attach the identity **and** select it for registry pulls:

```bash
az containerapp create --resource-group "$APP_RG" --name "$CUSTOMER_APP" \
    --environment "$ENV_NAME" \
    --user-assigned "$UAMI_RESOURCE_ID" --registry-identity "$UAMI_RESOURCE_ID" \
    --registry-server "$ACR_SERVER" --image "$CUSTOMER_IMAGE" \
    --target-port 8080 --ingress external \
    --env-vars "ASPNETCORE_URLS=http://+:8080" \
    --min-replicas 1 --max-replicas 1 \
    --workload-profile-name Consumption

CUSTOMER_FQDN=$(az containerapp show --name "$CUSTOMER_APP" \
    --resource-group "$APP_RG" --query properties.configuration.ingress.fqdn --output tsv)
printf 'Open https://%s/\n' "$CUSTOMER_FQDN"
curl --max-time 30 -I "https://$CUSTOMER_FQDN/"
```

**Checkpoint:** the HTTPS landing page loads and the revision is healthy. Stop here if you are doing the customer-only milestone.

For milestone 3, deploy each built actor image. This example assumes your Guest Experience implementation reads `PORT`; for .NET, substitute `ASPNETCORE_URLS=http://+:8081`.

```bash
az containerapp create --resource-group "$APP_RG" --name guestexperience \
    --environment "$ENV_NAME" \
    --user-assigned "$UAMI_RESOURCE_ID" --registry-identity "$UAMI_RESOURCE_ID" \
    --registry-server "$ACR_SERVER" \
    --image "$ACR_SERVER/restaurant/restaurant-guestexperience:$IMAGE_TAG" \
    --target-port 8081 --ingress internal --env-vars PORT=8081 \
    --min-replicas 1 --max-replicas 1 --workload-profile-name Consumption
```

Repeat for the remaining actors, substituting their names, image tags, target ports, and listener variables from the table. Then wire their outgoing endpoints.

### Wire endpoints and complete a restaurant visit

Retrieve the customer-facing actors' FQDNs and configure the customer:

```bash
GUEST_FQDN=$(az containerapp show --name guestexperience --resource-group "$APP_RG" \
    --query properties.configuration.ingress.fqdn --output tsv)
TABLE_FQDN=$(az containerapp show --name tableservice --resource-group "$APP_RG" \
    --query properties.configuration.ingress.fqdn --output tsv)
BILLING_FQDN=$(az containerapp show --name billing --resource-group "$APP_RG" \
    --query properties.configuration.ingress.fqdn --output tsv)

az containerapp update --name "$CUSTOMER_APP" --resource-group "$APP_RG" \
    --set-env-vars "APIs__GuestExperience=https://$GUEST_FQDN/" \
    "APIs__TableService=https://$TABLE_FQDN/" \
    "APIs__Billing=https://$BILLING_FQDN/"
```

Retrieve Delivery and Food Preparation FQDNs in the same way and configure **every outgoing link** in the table. For example, if Delivery reads `API_CUSTOMER` as an absolute URL, set it to `https://$CUSTOMER_FQDN/` so it can call the customer's delivery endpoints. Use `az containerapp update --set-env-vars` or the portal; do not assume Azure discovers dependencies automatically.

**Final checkpoint:** retrieve the menu, place an order, observe delivery, request the bill, and pay. Use customer and actor logs to trace the requests. Restarting or redeploying any actor may clear its in-memory state, so begin a fresh restaurant visit after configuration changes.

Optional reflection: after the working single-replica test, consider what changes would be required for multiple replicas or scale-to-zero. Which actors keep state? How would cold starts, retries, and duplicate delivery affect the user?

## Troubleshooting

Start with the resource group's **Deployments**, then the Container App's **Revisions**, **Log stream**, and **Metrics**. Console logs show your code's output; system logs explain provisioning, image pulls, and replica startup.

```bash
az containerapp revision list --name "$CUSTOMER_APP" \
    --resource-group "$APP_RG" --output table
az containerapp logs show --name "$CUSTOMER_APP" \
    --resource-group "$APP_RG" --type system --tail 30
az containerapp logs show --name "$CUSTOMER_APP" \
    --resource-group "$APP_RG" --type console --tail 30
```

| Symptom | What to check |
| --- | --- |
| CLI option not recognized | Use a current Azure CLI / Container Apps extension and the command's `--help`. Portal and CLI support evolves. |
| Authorization or provider-registration failure | Confirm the selected subscription and ask the instructor to check resource and role-assignment permissions. |
| Region/plan unavailable or quota error | Read the deployment error; use a supported region approved for your subscription. Do not switch to an expensive plan as a workaround. |
| Function editor missing/read-only | Check plan, OS, runtime, and deployment method; use the local-development route above. |
| Function returns 401/403 | Check Function authorization and the key; a permission failure is not the experiment's intended handler error. |
| ACR login/push fails | Check Docker is running, login server spelling, selected subscription, and your account's registry push permissions. |
| Image pull fails | Check image/tag existence, AMD64 support, attached identity, registry authentication identity, RBAC mode, `AcrPull` scope, ARM authentication, and role propagation. |
| App returns 502/503 or startup fails | Check revision/system logs and the actual listener; it must bind all interfaces on the ingress target port. |
| Landing page works, but menu/orders fail | Deploy the actors, set all outgoing variables, and use actual HTTPS ingress URLs. Check the called actor's logs. |
| Internal endpoint cannot be reached from laptop | Expected: internal ingress accepts traffic only from the same environment. Test through the customer or from an app inside that environment. |
| Metrics or invocations appear empty | Confirm Application Insights is enabled, the time range and selected resource are correct, and wait for ingestion. |
| Orders disappear or look inconsistent | In-memory state is lost on restart/revision changes and is not shared across replicas. Use one replica for this exercise. |

Before asking for help, record the stage, resource name, HTTP status, and sanitized error message. Never include keys, tokens, or full keyed function URLs.

## Cleanup

Delete **both** dedicated workshop resource groups: the Functions group (including its storage and monitoring) and the Container Apps group (including the registry, environment, identity, and logging resources). Stopping an app is not equivalent to deleting chargeable resources.

In the portal, review each group's resource list and select **Delete resource group**. Or, in your Bash session:

```bash
az account show --query '{name:name,id:id}' --output table
printf 'Review groups before deletion: %s and %s\n' "$FUNCTION_RG" "$APP_RG"
az resource list --resource-group "$FUNCTION_RG" --output table
az resource list --resource-group "$APP_RG" --output table
# These commands ask for confirmation. Do not delete a shared/class resource group.
az group delete --name "$FUNCTION_RG"
az group delete --name "$APP_RG"
az group exists --name "$FUNCTION_RG"
az group exists --name "$APP_RG"
```

**Cleanup checkpoint:** both existence checks return `false`, or the portal confirms both groups are gone. If you used another terminal, restore the exact group names first; if you skipped an exercise, only delete groups you actually created. If the portal created storage or monitoring resources elsewhere, review and delete those workshop-only resources too. Check Cost Management afterwards; billing data can lag behind deletion.
