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

We will deploy the first version (if you dare: the second version) of the Kata as distributed application in Azure.
This time we will use [Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/overview), a service that hosts prepared containers in the cloud.

For this exercise you can either use the Azure Portal/the UI - or follow the proposed `az` CLI commands!

### Prepare everything for the images

First we need to create a private container registry to hold our container images that we will deploy afterwards.

#### Using the UI

Search for 'Container Registry' and create a new one.

- Create a new resource group that will host your application (in the screenshot `dsa` is used)
- You need to provide a unique registry name: use `dsa25<group-number>`
- Make sure you choose an appropriate region (e.g. `West Europe` or `Austria East`)
- Pricing should be the `Basic` plan
- The rest of the settings can be kept with the defaults

![Container Registry Dialog](container_registry.png)

#### Using CLI

First create a resource group to hold our application

    az group create --name dsa --location austriaeast

Then we add the container registry

    az provider register --namespace Microsoft.ContainerRegistry
    az acr create --name dsa25<group-number> --resource-group dsa --sku Basic

### Build and Push Images to the registry

Now we have a container registry that can host our application images - let's prepare the images and push them!

On your hosts CLI make sure your logged in the container registry using the following command

    az acr login --name dsa25<group-number>

When we build images on our machine we need to make sure that containers are build with `linux/arm64`.
One way to achieve this can be done via multi builds, that can be enabled via the following command

    docker buildx create --use

Now we can build and push all docker images from our applications.
Let's start with the customer application - from the repository root:

    docker buildx build --platform linux/amd64,linux/arm64 --tag dsa25<group-number>.azurecr.io/restaurant/restaurant-customer:latest --push customer

Repeat this for each service that has an implementation and a `Dockerfile`. Replace `<group-number>`, `<service actor>`, and `<service folder>` with your registry name, image name, and the path to the service's build context:

    docker buildx build --platform linux/amd64,linux/arm64 --tag dsa25<group-number>.azurecr.io/restaurant/restaurant-<service actor>:latest --push <service folder>


#### Verify images work locally

Now pull and run the customer image locally to verify it starts. Open <http://localhost:8080> in your browser, then press `Ctrl+C` to stop the container:

    docker pull dsa25<group-number>.azurecr.io/restaurant/restaurant-customer:latest
    docker run --rm -p 8080:8080 dsa25<group-number>.azurecr.io/restaurant/restaurant-customer:latest

![Container on Registry Dialog](container_on_registry.png)

### Prepare the Container App to run our images

Now we will create the actual `container app` to run our services.

#### Using the UI

Let's create the customer app first in your resource group!
Choose a name for the customer app, e.g. `customer-application`and select `Germany West Central` as region.

![Create a Container App](container_app_create.png)

Name the container-app `customer-application` as well and select the correct image from your previously created registry.

![Configure Customer App](container_app_container.png)

For now we allow public ingress on port `8080` to be able to easily test our deployed application.

![Enable Public Ingress](container_app_ingress.png)

After creating the application you should be able to browse the URL and see the start screen of the customer application!

Now continue to setup the other services from the Kata in the same way.

After you've deployed all services you need to configure the environment variables so that the point to the correct endpoints.
You can do this by editing the existing image and setting the environment variables:

![Setting Environment Variables](functions_environment_variables.png)

Afterwards you should be able to use the customer application normally!

#### Using the CLI

This follows loosely this article: https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container-apps?tabs=acr%2Cbash&pivots=programming-language-powershell

First we need to create the environment the app uses

    az containerapp env create \
        --name dsa-app-environment \
        --resource-group dsa \
        --enable-workload-profiles \
        --location "germanywestcentral"

Then we create a storage account for the apps runtime

    az storage account create \
        --name dsastorageaccount25<group-number> \
        --location germanywestcentral \
        --resource-group dsa \
        --sku Standard_LRS \
        --allow-blob-public-access false \
        --allow-shared-key-access false

Now we need to create a managed-identity that runs our application and has access to resources

    principalId=$(az identity create --name dsa-user --resource-group dsa --location germanywestcentral --query principalId -o tsv)
    acrId=$(az acr show --name dsa25<group-number> --query id --output tsv)
    az role assignment create --assignee-object-id $principalId --assignee-principal-type ServicePrincipal --role acrpull --scope $acrId
    
    storageId=$(az storage account show --resource-group dsa --name dsastorageaccount25<group-number> --query 'id' -o tsv)
    az role assignment create --assignee-object-id $principalId --assignee-principal-type ServicePrincipal --role "Storage Blob Data Owner" --scope $storageId



Finally we create the actual container app for the `customer` application using the environment we specified earlier and the image we pushed

    UAMI_RESOURCE_ID=$(az identity show --name dsa-user --resource-group dsa --query id -o tsv)

    az containerapp create \
        --resource-group dsa \
        --name customer-app \
        --environment dsa-app-environment \
        --registry-identity $UAMI_RESOURCE_ID \
        --registry-server dsa25<group-number>.azurecr.io \
        --image dsa25<group-number>.azurecr.io/restaurant/restaurant-customer:latest \
        --target-port 8080 \
        --ingress external \
        --workload-profile-name "Consumption" \
        --query properties.configuration.ingress.fqdn

After running this command successfully you should see a message similar to _Container app created. Access your app at https://customer-app.<..some subdomain>.germanywestcentral.azurecontainerapps.io/_.
Clicking this link should take you to the customer start screen!

Now repeat the `az containerapp create` command for all the other services and then configure the paths to the other services using environment variables in the UI.

## Cleanup

Don't forget to manually delete your resource group once your done.
This ensures that your not paying/consuming any unnecessary resources.
You can delete either via the UI or by using the following command in the CLI

    az group delete --name dsa
