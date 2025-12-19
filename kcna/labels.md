# Recommended labels

These are recommended labels that "should" apply to every resource object:

* **app.kubernetes.io/name:** The name of the application
* **app.kubernetes.io/instance:** A unique name identifying the instance of an application
* **app.kubernetes.io/version:** The current version of the application (e.g., a semantic version number)
* **app.kubernetes.io/component:** The component within the architecture (e.g., frontend, backend, database)
* **app.kubernetes.io/part-of:** The name of a higher-level application this one is part of
* **app.kubernetes.io/managed-by:** The tool being used to manage the operation of the application (e.g., Helm, Kustomize, ArgoCD)
* **app.kubernetes.io/created-by:** The controller/user who created this resource

# Example usage

Shared labels and annotations share a common prefix: `app.kubernetes.io/`.
Labels without a prefix are considered are private to the user and not recommended for public use.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
    labels:
        app.kubernetes.io/name: mysql
        app.kubernetes.io/instance: mysql-db-01
        app.kubernetes.io/version: "5.7.21"
        app.kubernetes.io/component: database
        app.kubernetes.io/part-of: wordpress
        app.kubernetes.io/managed-by: Helm
        app.kubernetes.io/created-by: controller-manager
```