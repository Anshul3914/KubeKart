# KubeKart 🛒

KubeKart is a personalized fork of the Online Boutique microservices demo.  
It demonstrates a containerized microservices architecture (product catalog, cart, checkout, payment, recommendations and more). This fork includes custom branding (KubeKart), Indian Rupee (INR) currency support, and instructions for running the whole stack locally with **Minikube**.

---

## Highlights

- Multi-service demo with 11+ microservices (Go, Python, Node.js, Java).
- Local Kubernetes deployment using **Minikube**.
- Custom frontend branding and INR currency support.
- Docker-based build and easy redeploy workflow for local development.

---

## Tech stack

- Languages: **Go**, Python, Node.js, Java, C#
- RPC / communication: **gRPC**, HTTP
- Data: Redis (cart)
- Containerization: **Docker**
- Orchestration: **Kubernetes** (Minikube for local)
- Frontend: Go templates and static assets (SVG/CSS)

---

## Architecture

KubeKart contains the original demo microservices:

| Service                                              | Language      | Purpose |
| ---------------------------------------------------- | ------------- | ------- |
| frontend                                             | Go            | Serves the website (Go templates + static assets). |
| cartservice                                          | C#            | Stores shopping cart in Redis. |
| productcatalogservice                                | Go            | Product catalog & product metadata. |
| currencyservice                                      | Node.js       | Currency conversion. |
| paymentservice                                       | Node.js       | Mock payment processing. |
| shippingservice                                      | Go            | Shipping cost & mock shipping. |
| emailservice                                         | Python        | Mock email notifications. |
| checkoutservice                                      | Go            | Orchestrates checkout flow. |
| recommendationservice                                | Python        | Product recommendations. |
| adservice                                            | Java          | Text ads. |
| loadgenerator                                        | Python/Locust | Generates load for testing/demo. |

(Services live under `src/` — e.g. `src/frontend`, `src/cartservice`, etc.)

---

## What I changed in this fork

- Rebranded the frontend to **KubeKart** (logo and footer).
- Localized currency to **INR (₹)**.
- Removed or simplified demo-only footer messaging (optional).
- Added developer instructions for building and deploying locally with Minikube.

---

## Quickstart — Run locally with Minikube

These steps assume you have `minikube`, `kubectl`, `docker`, and `git` installed, and you are on a machine that can run Minikube (WSL2/Windows, macOS, Linux).

1. Clone this repository (or use your fork).
```bash
git clone https://github.com/Anshul3914/KubeKart.git
cd KubeKart
```

2. Start Minikube (adjust resources to match your system).
```bash
minikube start --driver=docker --memory=3072 --cpus=2
```

3. (Optional) Point your shell's Docker CLI to Minikube's Docker daemon so images built locally are available to the cluster:
```bash
eval $(minikube -p minikube docker-env)
```

4. Deploy all manifests (this creates services and deployments using the repository's release manifest):
```bash
kubectl apply -f release/kubernetes-manifests.yaml
```

5. If you changed frontend templates or static assets (logo, footer, INR changes), build a new frontend image and tell the deployment to use it:

```bash
# from repo root (ensure Docker CLI points to minikube's daemon if you want local image available)
eval $(minikube -p minikube docker-env)

# build a fresh image tag (use --no-cache if needed)
docker build --no-cache -t frontend:local ./src/frontend

# find container name used by the deployment (usually "server")
CONTAINER_NAME=$(kubectl get deployment frontend -n default -o jsonpath='{.spec.template.spec.containers[0].name}')
echo "Using container: $CONTAINER_NAME"

# update the deployment to use your image
kubectl set image deployment/frontend -n default $CONTAINER_NAME=frontend:local

# watch rollout
kubectl rollout status deployment/frontend -n default
```

6. Confirm all pods are running:
```bash
kubectl get pods -A -o wide
```

7. Open the frontend in your browser:
```bash
minikube service frontend-external --url
# open the printed URL in a browser and hard-refresh if necessary (Ctrl+Shift+R)
```

---

## Tips for frontend edits (logo / templates / static files)

- The frontend copies `templates/` and `static/` into the image at build time. If you update templates or static files, rebuild with a new tag (unique or `--no-cache`) and patch the deployment (see steps above).
- If the browser still shows an old logo:
  - Hard-refresh the page or open in incognito to avoid caching.
  - Verify the image inside the running pod:
    ```bash
    POD=$(kubectl get pods -n default -l app=frontend -o jsonpath='{.items[0].metadata.name}')
    kubectl exec -n default $POD -- cat /src/static/icons/Hipster_NavLogo.svg | sed -n '1,40p'
    ```
  - If the file in the pod is old, rebuild the image with `--no-cache` and redeploy.

---

## Remove session / deployment details from footer (optional)

If you prefer not to show session-id / request-id / deployment details in the footer, make the function that populates template data a no-op. Example (adjust to your existing function name in your fork):

```go
// example: src/frontend/deployment_details.go
func addDeploymentDetails(data *TemplateData, r *http.Request) {
    // intentionally left blank to avoid exposing session/deployment metadata
    return
}
```

After editing, rebuild and redeploy the frontend as shown above.

---

## Screenshots

| Home Page                                                                                                         | Checkout Screen                                                                                                    |
| ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| [![Screenshot of store homepage](/docs/img/online-boutique-frontend-1.png)](/docs/img/online-boutique-frontend-1.png) | [![Screenshot of checkout screen](/docs/img/online-boutique-frontend-2.png)](/docs/img/online-boutique-frontend-2.png) |

---

## Architecture

**Online Boutique** is composed of 11 microservices written in different
languages that talk to each other over gRPC.

[![Architecture of
microservices](/docs/img/architecture-diagram.png)](/docs/img/architecture-diagram.png)

Find **Protocol Buffers Descriptions** at the [`./protos` directory](/protos).

| Service                                              | Language      | Description                                                                                                                       |
| ---------------------------------------------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| [frontend](/src/frontend)                           | Go            | Exposes an HTTP server to serve the website. Does not require signup/login and generates session IDs for all users automatically. |
| [cartservice](/src/cartservice)                     | C#            | Stores the items in the user's shopping cart in Redis and retrieves it.                                                           |
| [productcatalogservice](/src/productcatalogservice) | Go            | Provides the list of products from a JSON file and ability to search products and get individual products.                        |
| [currencyservice](/src/currencyservice)             | Node.js       | Converts one money amount to another currency. Uses real values fetched from European Central Bank. It's the highest QPS service. |
| [paymentservice](/src/paymentservice)               | Node.js       | Charges the given credit card info (mock) with the given amount and returns a transaction ID.                                     |
| [shippingservice](/src/shippingservice)             | Go            | Gives shipping cost estimates based on the shopping cart. Ships items to the given address (mock)                                 |
| [emailservice](/src/emailservice)                   | Python        | Sends users an order confirmation email (mock).                                                                                   |
| [checkoutservice](/src/checkoutservice)             | Go            | Retrieves user cart, prepares order and orchestrates the payment, shipping and the email notification.                            |
| [recommendationservice](/src/recommendationservice) | Python        | Recommends other products based on what's given in the cart.                                                                      |
| [adservice](/src/adservice)                         | Java          | Provides text ads based on given context words.                                                                                   |
| [loadgenerator](/src/loadgenerator)                 | Python/Locust | Continuously sends requests imitating realistic user shopping flows to the frontend.