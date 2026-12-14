---
parser: v2
auto_validation: true
time: 60
tags: [ tutorial>intermediate, topic>cloud, software-product>sap-business-technology-platform ]
primary_tag: software-product>sap-btp--kyma-runtime
author_name: Grzegorz Karaluch
author_profile: https://github.com/grego952
---

# Deploy a Serverless Function in Kyma runtime on SAP platform
<!-- description --> Learn how to run a prototype Function in a Kyma cluster, mount a service binding Secret, iterate on your code, and then graduate the Function to a containerized application.

## Prerequisites
  - [Set Up Kyma runtime on SAP platform](https://developers.sap.com/tutorials/cp-kyma-getting-started.html)
  - [Install Kyma CLI](https://kyma-project.io/#/cli/user/README)
  - `kubectl` configured to connect to your Kyma cluster
  - Docker CLI installed and available in your `PATH`
  - A [Docker Hub](https://hub.docker.com) account and `docker login` completed

## You will learn
  - How to initialize and deploy a Node.js Function with Kyma CLI
  - How to update a Function and trigger a rebuild
  - How to mount a service binding Secret for service access
  - How to eject a Function into a self-contained application workspace
  - How to build and push a container image and deploy the ejected application

## Intro

Kyma runtime on SAP platform includes the Serverless module, which lets you run event-driven or HTTP-triggered logic as Kubernetes-native Functions, without managing container images or Deployments. Functions are ideal for rapid prototyping: You write code inline, and Kyma handles the runtime scaffolding.

When your prototype is ready, you can *eject* the Function into a standard workspace that contains source files, a `Dockerfile`, and Kubernetes manifests. From there, you build a fixed container image, push it to a registry, and deploy it as a regular Kubernetes workload, which gives you full control over CI/CD.

This tutorial walks you through the entire journey, using a Node.js Function that connects to a service, such as SAP HANA Cloud, as an example.

All commands in this tutorial run in the `default` namespace.

---

### Enable the Required Kyma Modules

Before you create a Function, make sure that the Serverless module runs in your cluster.

1. List the available modules:

    ```bash
    kyma module catalog
    ```

    Find `serverless` in the list.

2. Enable the Serverless module with its default configuration:

    ```bash
    kyma module add serverless --default-config-cr
    ```

3. Verify that the module is installed:

    ```bash
    kyma module list
    ```

    Confirm that `serverless` is listed and that both the `MODULE STATUS` and `INSTALLATION STATUS` columns show `Ready` before you continue. The command can also print a log message about client-side throttling. You can ignore it.

### Create and Deploy a Function

1. Create a working directory and initialize the local source and dependency files:

    ```bash
    mkdir my-function && cd my-function
    kyma function init
    ```

    Kyma CLI creates a `handler.js` file and a `package.json` file in the current directory, using the default Node.js runtime. The generated `handler.js` contains sample code, which you replace in the next step.

2. Open `handler.js` and replace its content with a simple HTTP handler:

    ```javascript
    module.exports = {
      main: async function (event, context) {
        return "Hello from Kyma Serverless!";
      },
    };
    ```

3. Deploy the Function to the cluster. Pass your local source and dependency files with the `--source` and `--dependencies` flags:

    ```bash
    kyma function create my-function \
      --source ./handler.js \
      --dependencies ./package.json
    ```

    > ### Note:
    > The `create` command applies the full Function specification. If you omit `--source` or `--dependencies`, the command uses the built-in default source instead of your files.

4. Wait for the Function to become ready:

    ```bash
    kyma function get my-function
    ```

    Wait until the `RUNNING` column shows `True` before you continue. This can take a minute.

5. Check the response of the Function. The Function isn't exposed outside the cluster, so use port forwarding. In the first terminal window, run:

    ```bash
    kubectl port-forward svc/my-function 8080:80
    ```

    In a second terminal window, run:

    ```bash
    curl localhost:8080
    ```

    You get the response `Hello from Kyma Serverless!`. To stop port forwarding, press `Ctrl+C` in the first terminal window.

### Update the Function and Trigger a Rebuild

Because `kyma function create` applies the Function specification, you can run it again to publish code changes. Kyma then rebuilds the Pod with the new source.

1. Edit `handler.js` to return a different message:

    ```javascript
    module.exports = {
      main: async function (event, context) {
        return "Updated response from Kyma Serverless!";
      },
    };
    ```

2. Apply the updated source:

    ```bash
    kyma function create my-function \
      --source ./handler.js \
      --dependencies ./package.json
    ```

3. Confirm that the Function restarts with the new code:

    ```bash
    kyma function get my-function
    ```

    Wait until the `RUNNING` column shows `True` again. The value in the `GENERATION` column increases by one, and a new Pod replaces the old one. You can check it with `kubectl get pods`.

4. Check that the Function serves the updated response. Start port forwarding in the first terminal window, and call the Function in the second terminal window:

    ```bash
    kubectl port-forward svc/my-function 8080:80
    ```

    ```bash
    curl localhost:8080
    ```

    You get the response `Updated response from Kyma Serverless!`, without a manual image build or deployment step. Press `Ctrl+C` in the first terminal window to stop port forwarding.

### Mount a Service Binding Secret

> ### Note:
> This section is optional. You need an existing service binding Secret in your cluster namespace to follow these steps. If you don't have one, skip ahead to [Eject the Function to an Application Workspace](#eject-the-function-to-an-application-workspace).

A service binding gives your workload the credentials for a service instance, such as SAP HANA Cloud. When you create a ServiceInstance resource and a ServiceBinding resource in your cluster, the SAP BTP Operator module stores the credentials in a Kubernetes Secret. If you mount that Secret into the Function, your code reads the credentials from files instead of having them hardcoded.

1. Confirm that the service binding Secret exists in your namespace. Replace `{SECRET_NAME}` with the name of your binding Secret, for example, `hana-hdi-binding`:

    ```bash
    kubectl get secret {SECRET_NAME}
    ```

2. Reapply the Function with the Secret mounted at `/bindings/hana`. Keep `--source` and `--dependencies` so that the command preserves your code:

    ```bash
    kyma function create my-function \
      --source ./handler.js \
      --dependencies ./package.json \
      --secret-mount {SECRET_NAME}=/bindings/hana
    ```

    Kyma restarts the Function Pod with the Secret mounted at `/bindings/hana`. Your code can then read the credentials from that path.

3. Wait until the new Pod runs, and list the mounted files. Replace `{POD_NAME}` with the name of the new Function Pod from the `kubectl get pods` output:

    ```bash
    kubectl get pods
    kubectl exec {POD_NAME} -- ls /bindings/hana
    ```

    The command lists one file for each key of the Secret.

    > ### Note:
    > To connect to SAP systems through destinations, use the [SAP Cloud SDK for Node.js](https://sap.github.io/cloud-sdk/docs/js/getting-started). For a full example of connecting to SAP HANA from a Kyma Function, see the [BTP integration scenario](https://github.com/kyma-project/cli/tree/main/tests/btp) in the Kyma CLI repository.

### Eject the Function to an Application Workspace

When your prototype is ready, use `kyma function eject` to generate a self-contained workspace. The workspace contains your source files wrapped in the serving framework that Serverless uses, a `Dockerfile`, and Kubernetes manifests, ready for a standard CI/CD pipeline.

1. Run the eject command. Specify a target directory and an application name:

    ```bash
    kyma function eject my-function \
      --namespace default \
      --dir ./my-function-app \
      --target-app-name my-function-app
    ```

    The command generates the following structure in `./my-function-app`:

    ```
    my-function-app/
    ├── handler.js         # Your Function source
    ├── server.mjs         # Serverless web-serving framework
    ├── package.json       # Your dependencies plus serving dependencies
    ├── Dockerfile         # Image build instructions
    ├── Makefile           # Helper build and deploy targets
    ├── README.md
    ├── .gitignore
    ├── .dockerignore
    ├── lib/               # Serverless runtime helpers (CloudEvents, tracing, metrics)
    │   ├── ce.js
    │   ├── helper.js
    │   ├── metrics.js
    │   └── tracer.js
    └── k8s/
        ├── deployment.yaml
        └── service.yaml
    ```

2. Review the generated `Dockerfile` and `k8s/` manifests. The Deployment manifest includes the environment variables, Secret mounts, and resource configuration from the original Function. Its container is named `function`, and its image is set to the placeholder `image:tag`, which you replace with your own image in the next section.

    > ### Note:
    > The generated Deployment and Service use the label `serverless.kyma-project.io/resource: deployment` in their selectors. The manifests also contain the namespace of the original Function. After you eject, the application is a regular Kubernetes Deployment and Service that you manage with your own CI/CD pipeline.

### Build and Deploy the Ejected Application

Build a container image from the ejected workspace, push it to Docker Hub, and deploy the application to your cluster.

1. Log in to Docker Hub:

    ```bash
    docker login
    ```

2. Build the container image.

    > ### Note:
    > If you're using a device with a non-x86 processor (for example, MacBook with Apple Silicon), set the `DOCKER_DEFAULT_PLATFORM` environment variable before building:
    > ```bash
    > export DOCKER_DEFAULT_PLATFORM=linux/amd64
    > ```

    Replace `{DOCKERHUB_USERNAME}` with your Docker Hub username:

    ```bash
    docker build -t {DOCKERHUB_USERNAME}/my-function-app:latest ./my-function-app
    ```

3. Push the image:

    ```bash
    docker push {DOCKERHUB_USERNAME}/my-function-app:latest
    ```

    > ### Note:
    > The cluster pulls the image from Docker Hub without credentials, so the image repository must be public. If you use a private repository, create an image pull Secret and reference it in the Deployment manifest.

4. Replace the placeholder image in the Deployment manifest. Target the `function` container:

    ```bash
    kubectl set image -f ./my-function-app/k8s/deployment.yaml \
      function={DOCKERHUB_USERNAME}/my-function-app:latest \
      --local -o yaml > ./my-function-app/k8s/deployment-image.yaml
    ```

5. Apply the Service and the updated Deployment:

    ```bash
    kubectl apply -f ./my-function-app/k8s/service.yaml
    kubectl apply -f ./my-function-app/k8s/deployment-image.yaml
    ```

6. Wait for the Deployment to roll out:

    ```bash
    kubectl rollout status deployment/my-function-app
    ```

7. Check the response of the application. Start port forwarding in the first terminal window, and call the application in the second terminal window:

    ```bash
    kubectl port-forward svc/my-function-app 8080:80
    ```

    ```bash
    curl localhost:8080
    ```

    You get the same response as from the Function. Press `Ctrl+C` in the first terminal window to stop port forwarding.

    The ejected Service is cluster-internal by default. To expose the application outside the cluster, create an APIRule.

### Clean Up the Resources

If you no longer need the resources created in this tutorial, remove them.

1. Remove the Function:

    ```bash
    kubectl delete function my-function
    ```

2. Remove the ejected application:

    ```bash
    kubectl delete deployment/my-function-app service/my-function-app
    ```

3. If you no longer need the image, delete the `my-function-app` repository in Docker Hub.
