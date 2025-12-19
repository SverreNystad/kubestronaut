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

## Syntax and character set

Labels are key/value pairs. Valid label keys have two segments: an optional prefix and name, separated by a slash (/). The name segment is required and must be 63 characters or less, beginning and ending with an alphanumeric character ([a-z0-9A-Z]) with dashes (-), underscores (_), dots (.), and alphanumerics between. The prefix is optional. If specified, the prefix must be a DNS subdomain: a series of DNS labels separated by dots (.), not longer than 253 characters in total, followed by a slash (/).

If the prefix is omitted, the label Key is presumed to be private to the user. Automated system components (e.g. kube-scheduler, kube-controller-manager, kube-apiserver, kubectl, or other third-party automation) which add labels to end-user objects must specify a prefix.

The `kubernetes.io/` and `k8s.io/` prefixes are reserved for Kubernetes core components.

Valid label value:
* must be 63 characters or less (can be empty),
* unless empty, must begin and end with an alphanumeric character ([a-z0-9A-Z]),
* could contain dashes (-), underscores (_), dots (.), and alphanumerics between.

For example, here's a manifest for a Pod that has two labels environment: production and app: nginx:

K8 objects like Services and Replicasets will target pods based on label selectors.

```yaml
```



```bash
kubectl get pods --selector env=production
kubectl get pods -l env=production
```