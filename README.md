# Cloud Computing k8s Security: Setup Guide

This guide sets up the local development environment for our Cloud Computing project: a [kind](https://kind.sigs.k8s.io/) cluster running the vulnerable target app [Unguard](https://github.com/dynatrace-oss/unguard) and the attack tool [Invadium](https://github.com/dynatrace-oss/invadium). 

For the background and goals of the project, see [proposal.md](proposal.md).

> **Warning:** Unguard is insecure by design. Only run this setup on a local machine and never expose its ports to a public network.

## Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Step 1: Create the cluster and deploy Invadium](#step-1-create-the-cluster-and-deploy-invadium)
4. [Step 2: Deploy Unguard](#step-2-deploy-unguard)
5. [Step 3: Deploy Falco Monitoring](#step-3-deploy-falco-monitoring)
6. [Verifying the setup](#verifying-the-setup)
7. [Troubleshooting](#troubleshooting)
8. [Teardown](#teardown)

## Overview

After following this guide, the cluster looks like this:

| Namespace         | What runs there                                            | How to reach it                            |
| ----------------- | ---------------------------------------------------------- | ------------------------------------------ |
| `ingress-nginx`   | NGINX ingress controller                                   | routes `invadium.kube` into the cluster    |
| `invadium`        | Invadium frontend + backend; exploit pods are started here | <http://invadium.kube>                     |
| `cloud-computing` | Unguard microservices, MariaDB, Envoy proxy                | <http://localhost:8080> (via port-forward) |

Two things are worth knowing before you start:

- **Invadium is built from source.** We clone the Invadium repository and use [Skaffold](https://skaffold.dev/) to build its images and deploy them into the cluster. The kind cluster is also created with the config file from that repository, so **all commands in Step 1 are run from the root of the cloned Invadium repository**.
- **Unguard is installed from published Helm charts.** No clone is needed for Step 2.

## Prerequisites

Install the following tools. The versions are the ones we tested with; newer versions should work too.

| Tool                              | Used for                                    | Install docs                                                                        |
| --------------------------------- | ------------------------------------------- | ----------------------------------------------------------------------------------- |
| Docker (with the `buildx` plugin) | runs the kind nodes, builds Invadium images | <https://docs.docker.com/engine/install/> (`docker-buildx-plugin` package on Linux) |
| kind                              | local Kubernetes cluster                    | <https://kind.sigs.k8s.io/docs/user/quick-start/#installation>                      |
| kubectl                           | talking to the cluster                      | <https://kubernetes.io/docs/tasks/tools/>                                           |
| Helm                              | installing Unguard and MariaDB              | <https://helm.sh/docs/intro/install/>                                               |
| Skaffold                          | building and deploying Invadium             | <https://skaffold.dev/docs/install/>                                                |

Check that everything is installed:

```bash
docker buildx version
kind version
kubectl version --client
helm version
skaffold version
```

**Resources:** Unguard runs many pods (a dozen services plus databases). Make sure Docker has enough memory available; on Docker Desktop, increase the memory limit in the settings if pods stay in `Pending`.

## Step 1: Create the cluster and deploy Invadium

### 1.1 Clone Invadium

```bash
git clone https://github.com/dynatrace-oss/invadium.git
cd invadium
```

All following commands in Step 1 are run from this directory.

### 1.2 Create the kind cluster

```bash
kind create cluster --name cloud-computing --config ./k8s-manifests/localdev/kind/cluster-config.yaml
```

This creates a single cluster named `cloud-computing` and switches your `kubectl` context to `kind-cloud-computing`. The config file from the Invadium repository prepares the node so that an ingress controller can receive traffic from your host.

Check that the cluster is up:

```bash
kubectl cluster-info --context kind-cloud-computing
```

### 1.3 Deploy the ingress controller

Invadium's frontend is exposed through an Ingress, so the cluster needs an ingress controller. We use the kind-specific manifest of ingress-nginx:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/helm-chart-4.2.1/deploy/static/provider/kind/deploy.yaml
```

Wait until the controller is ready before continuing (otherwise the Invadium Ingress cannot be created):

```bash
kubectl wait -n ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s
```

### 1.4 Fix the Skaffold post-deploy hook (Linux)

After deploying, Skaffold runs a hook script that copies the exploit definitions from `./exploits/config` into the Invadium backend. On newer Linux versions, the hook as defined upstream fails because the `-c` counts as an extra argument passed to bash. Open `skaffold.yaml`, find the `hooks.after` section for `darwin`/`linux` and replace it with:

```yaml
hooks:
  after:
    - host:
        os: [darwin, linux]
        command:
          [
            "/bin/bash",
            "./k8s-manifests/hooks/copy-data.sh",
            "./exploits/config",
          ]
```

Leave the Windows (`powershell.exe`) hook unchanged.

### 1.5 Build and deploy Invadium

```bash
skaffold run -p localdev
```

This builds the `invadium-backend` and `invadium-frontend` images with Docker BuildKit, loads them into the kind cluster, applies the manifests of the `localdev` profile (namespace, config, service account, volume claim, backend, frontend, ingress) and finally runs the hook from step 1.4.

The first run takes a few minutes because the images are built from scratch.

> **Note:** The `localdev` profile in `skaffold.yaml` would normally only activate automatically for a kube context named `kind-invadium`. Because we pass `-p localdev` explicitly, it also works with our `kind-cloud-computing` context.

### 1.6 Make the frontend reachable

The Ingress routes requests for the host name `invadium.kube`. Point that name to your machine by adding this line to `/etc/hosts` (requires `sudo`):

```
127.0.0.1 invadium.kube
```

For example:

```bash
echo "127.0.0.1 invadium.kube" | sudo tee -a /etc/hosts
```

The Invadium frontend is now available at <http://invadium.kube>.

## Step 2: Deploy Unguard

Unguard and its MariaDB database are installed with Helm into the namespace `cloud-computing`. These commands can be run from any directory.

### 2.1 Add the Bitnami chart repository

Unguard's like-service and membership-service need a MariaDB database, which we install from the Bitnami chart repository:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

### 2.2 Install MariaDB

```bash
helm install unguard-mariadb bitnami/mariadb \
  --version 11.5.7 \
  --set primary.persistence.enabled=false \
  --set image.repository=bitnamilegacy/mariadb \
  --wait \
  --namespace unguard --create-namespace
```

- `--version 11.5.7`: Pinned version of `mariadb` Unguard is confirmed to work with. Specified in the Unguard `README`.
- `--set image.repository=bitnamilegacy/mariadb`: Bitnami moved its older images to the `bitnamilegacy` repository on Docker Hub.
- `--set primary.persistence.enabled=false`: no persistent volume; the database is reset whenever its pod restarts. That is fine for a test environment.
- `--wait`: Helm only returns once the database pod is ready.

### 2.3 Install Unguard

```bash
helm install unguard oci://ghcr.io/dynatrace-oss/unguard/chart/unguard \
  --wait \
  --namespace unguard --create-namespace
```

The chart is pulled directly from the GitHub Container Registry. Pulling all images can take several minutes on the first install.

### 2.4 Open Unguard in the Browser

The Ingress routes requests for the host name `unguard.kube`. Point that name to your machine by adding this line to `/etc/hosts` (requires `sudo`):

```
127.0.0.1 unguard.kube
```

For example:

```bash
echo "127.0.0.1 unguard.kube" | sudo tee -a /etc/hosts
```

The Unguard frontend is now available at <http://unguard.kube>.

## Verifying the setup

**All pods are running:**

```bash
kubectl get pods -n ingress-nginx
kubectl get pods -n invadium
kubectl get pods -n unguard
```

Every pod should be `Running` (or `Completed` for one-off jobs), with all containers ready.

**Services and ports of Unguard:**

```bash
kubectl get svc -n unguard
```

This lists every Unguard microservice and its port. These are the internal addresses exploits use to reach the services from inside the cluster, e.g. `http://unguard-envoy-proxy.cloud-computing.svc.cluster.local:8080`.

**Web UIs:**

- <http://invadium.kube> shows the Invadium frontend with the available exploits.
- <http://unguard.kube> shows the Unguard start page.

## Step 3: Deploy Falco Monitoring

Falco is a cloud-native runtime security tool that monitors system calls and detects suspicious behavior inside containers. We use Falco to monitor the Kubernetes cluster and detect potentially malicious activity performed by Invadium against Unguard.

### 3.1 Install Falco Operator

First, add the Falco Helm charts to the repository:

```bash
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm repo update
```

Afterwards install the Falco Operator:

```bash
helm install falco-operator falcosecurity/falco-operator --namespace falco-operator --create-namespace
```

The operator installs the necessary Custom Resource Definitions (CRDs), permissions, and deployment.



Verify that the operator is running:

```
kubectl get pods -n falco-operator
kubectl wait pods --for=condition=Ready --all -n falco-operator
```

The first command should print `falco-operator-<id>` with status `Running`, and the second one should return `pod/falco-operator-<id> condition met`.

### 3.2 Deploy Falco

Create a Falco instance with default settings:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: instance.falcosecurity.dev/v1alpha1
kind: Falco
metadata:
  name: falco
spec: {}
EOF
```

And check that the Falco pods are running on the node:

```bash
kubectl get falco
kubectl get pods -l app.kubernetes.io/name=falco
```

You should an entry for `falco` of type `DaemonSet`, and another entry for `falco-bbwv2` with the status `Running`.

```

### 3.3 Add Container Plugin

The container plugin provides additional information about containers, such as container IDs, names, and images. Custom rules use these fields to identify suspicious activity inside specific containers:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: artifact.falcosecurity.dev/v1alpha1
kind: Plugin
metadata:
  name: container
spec:
  ociArtifact:
    image:
      repository: falcosecurity/plugins/plugin/container
      tag: latest
    registry:
      name: ghcr.io
EOF
```

### 3.4 Add Default Detection Rules

Falco needs detection rules to identify suspicious behavior. We use the official Falco ruleset as a starting point:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: artifact.falcosecurity.dev/v1alpha1
kind: Rulesfile
metadata:
  name: falco-rules
spec:
  ociArtifact:
    image:
      repository: falcosecurity/rules/falco-rules
      tag: latest
    registry:
      name: ghcr.io
  priority: 50
EOF
```

Check rulesfiles status:

```bash
kubectl get rulesfiles
```

This should return a table with one entry: `falco-rules`.
Falco will automatically pick up the rules and start monitoring.

### 3.5 Define Custom Rules

The default Falco rules provide general security monitoring. However, we also want to detect activities that are specifically relevant to our project. To do so, we define a `yaml` file which follows the [basic elements of a Falco ruleset](https://falco.org/docs/concepts/rules/basic-elements/) and conforms to the [condition syntax](https://falco.org/docs/concepts/rules/conditions/). To further specify conditions, we make use of [supported files](https://falco.org/docs/reference/rules/supported-fields/). For a ruleset to be valid, it must contain and assign values to the fields `rule`, `desc`, `condition`, `output` and `priority`. We also may use reusable macros, either from the provided [default list](https://falco.org/docs/reference/rules/default-macros/) or our user-defined ones, to make writing rulesets easier.

Below is an example of such a file:

```yaml
- rule: shell_in_container
  desc: notice shell activity within a container
  condition: >
    (evt.type in (execve, execveat)) and
    container.id != host and 
    (proc.name = bash or
     proc.name = ksh)
  output: >
    shell in a container |
    user=%user.name container_id=%container.id container_name=%container.name 
    shell=%proc.name parent=%proc.pname cmdline=%proc.cmdline
  priority: WARNING
```

### 3.6 Apply Custom Ruleset

We can load our custom ruleset via two methods.

First, we can use helm to use our custom rules in conjunction with the default rules:

```bash
helm upgrade -i falco \
    --set falcoctl.artifact.install.enabled=false \
    --set falcoctl.artifact.follow.enabled=false \
    -f custom_rules.yaml
```

If we exclusively want to use our custom ruleset, we use ConfigMaps:

```bash
helm install falco -f ./custom_rules.yaml \
    --set "falco.rules_files={/etc/falco/rules.d}" \
    --set falcoctl.artifact.install.enabled=false \
    --set falcoctl.artifact.follow.enabled=false
```

### 3.7 Monitor Falco Logs

To monitor Falco events in real time, first find the Falco pod:

```bash
kubectl get pods -n default | grep falco
```

Follow the logs continuously:

```bash
kubectl logs -n default <falco-pod-name> -c falco -f
```

## Troubleshooting

| Problem                                                       | Likely cause and fix                                                                                                                                                                       |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `skaffold run` fails while creating the Ingress               | The ingress controller was not ready yet. Run the `kubectl wait` command from step 1.3, then run Skaffold again.                                                                           |
| `skaffold run` fails in the `after` hook on Linux             | The hook in `skaffold.yaml` was not changed. Apply step 1.4.                                                                                                                               |
| Skaffold build fails with a BuildKit/buildx error             | The Docker buildx plugin is missing. Install `docker-buildx-plugin` and check with `docker buildx version`.                                                                                |
| <http://invadium.kube> or <http://unguard.kube> does not load | Check the `/etc/hosts` entry (step 1.6) and that the ingress controller pod is running.                                                                                                    |
| Exploits are missing in the Invadium UI                       | The hook did not copy them. Re-run `skaffold run -p localdev`.                                                                                                                             |
| `helm install unguard-mariadb` times out                      | Wrong chart version or image. Use exactly the command from step 2.2. Check the pod with `kubectl describe pod -n cloud-computing -l app.kubernetes.io/name=mariadb` for image pull errors. |
| Unguard pods stay `Pending`                                   | Not enough memory or CPU for the kind node. Increase Docker's resource limits.                                                                                                             |
| Unguard pods are in `CrashLoopBackOff` right after install    | Some services start before MariaDB is ready and restart a few times. Wait a minute; if they keep crashing, check `kubectl logs -n cloud-computing <pod>`.                                  |

## Teardown

Remove only Unguard:

```bash
helm uninstall unguard unguard-mariadb -n unguard
```

Remove only Invadium (from the Invadium repository root):

```bash
skaffold delete -p localdev
```

Delete the whole cluster, including everything above:

```bash
kind delete cluster --name cloud-computing
```

Finally, remove the `127.0.0.1 invadium.kube` and `127.0.0.1 unguard.kube` line from `/etc/hosts` if you no longer need it.

# Cloud Computing k8s Security: Invadium exploits Setup Guide

Now as you have the cluster running locally, we configure invadium to run the exploints.
Make sure that your local cluster is running.

## SSRF exploit

### What is SSRF

A Server-Side Request Forgery (SSRF) attack is when an attacker tricks a server, so that the server executes a network request, which the attacker can not execute due to missing permissions. In our example we take it even further by passing a file-url to the local system which then gives the attacker access to a local ca cert and jwt.

### Unguard SSRF attack surface

Unguard has a service called `unguard-proxy-service`. This service has an api.
See file [ProxyController.java](https://github.com/dynatrace-oss/unguard/blob/main/src/proxy-service/src/main/java/org/dynatrace/ssrfservice/ProxyController.java)

We can call the api endpoint GET http://unguard-proxy-service.unguard.svc.cluster.local/image?url=whatever-url, and the proxy-service is calling the url for us, providing us with the result of the nested call to `whatever-url`.
`whatever-url` can be, yeah, a lot. It can be the url of a local service or the url to a ressource in the internet, as our proxy-service has internet access. In our example, we pass a file-url to access the local filesystem of our proxy-service. Specifically we focus on two urls, namely `file:///var/run/secrets/kubernetes.io/serviceaccount/token` and `file:///var/run/secrets/kubernetes.io/serviceaccount/ca.crt`.
With that we can get the jwt and the API server CA certificate of the proxy-service through SSRF.
After the call, the attacker owns both files and can now access critical administrative cluster apis.
In our exploit we create a new pod `ssrf-pwned` and run it.
Voilà, SSRF at it's best.

### Creating the invadium SSRF attack

Pull image and provide to the cluster:

```bash
docker pull curlimages/curl:8.11.1
kind load docker-image curlimages/curl:8.11.1 --name cloud-computing
```

First, we have to find the `invadium-backend` pods name. To list all pods of namespace `invadium` run the following command:

```bash
kubectl -n invadium get pods
```

Copy the name of the `invadium-backend` pod.
Copy the file `invadium/unguard-ssrf.yaml` to the invadium-backend pod with the following command:

```bash
kubectl cp ./invadium/unguard-ssrf.yaml invadium/<invadium-backend-pod-name>:/config
```

You can connect to the `invadium-backend` pod docker container to check if the file was successfully copied. For this run the following command:

```bash
kubectl exec -n invadium -it <invadium-backend-pod-name> -- /bin/sh
```

Now restart the invadium namespace, which will load the new invadium configuration file `unguard-ssrf.yaml`.

```bash
kubectl rollout restart deployment -n invadium
```

You are all set up to run the SSRF attack.
Open `http://invadium.kube/`. You should see an exploit called `Unguard SSRF` in the UI.
Now, click yourself through the exploit.