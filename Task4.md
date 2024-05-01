
# Kubernetes workload identity 
(https://azure.github.io/azure-workload-identity/docs/quick-start.html#1-complete-the-installation-guide)

- [ ] spin up AKS cluster in your subscription

- [ ] login to the cluster using the kubectl. You can use Azure cloud shell...
  - `az login`
  - `az aks list`  
  - `az aks get-credentials -n pa193-aks -g pa193`

- [ ] enable workload identity on the AKS cluster 

      ## az aks update -g myResourceGroup -n myAKSCluster --enable-oidc-issuer 

- [ ]  Retrieve OIDC_ISSUER_URL
``` 
az aks show --resource-group <resource_group> --name <cluster_name> --query "oidcIssuerProfile.issuerUrl" -otsv 
```

- [ ] Install mutating admission webhooks 

```
export AZURE_TENANT_ID="$(az account show -s <YOUR SUBSCRIPTION> --query tenantId -otsv)"

helm repo add azure-workload-identity https://azure.github.io/azure-workload-identity/charts
helm repo update
helm install workload-identity-webhook azure-workload-identity/workload-identity-webhook \
   --namespace azure-workload-identity-system \
   --create-namespace \
   --set azureTenantID="${AZURE_TENANT_ID}"
```

- [ ]  Fill the env variables. For me it was:

```
# environment variables for the Azure Key Vault resource
export KEYVAULT_NAME="pa193-keyvault-lumir"   
export KEYVAULT_SECRET_NAME="test"
export RESOURCE_GROUP="pa193"
export LOCATION="uksouth"


# environment variables for the user-assigned managed identity
# [OPTIONAL] Only set this if you're using a user-assigned managed identity as part of this tutorial
export USER_ASSIGNED_IDENTITY_NAME="pod-identity"

# environment variables for the Kubernetes service account & federated identity credential
export SERVICE_ACCOUNT_NAMESPACE="default"
export SERVICE_ACCOUNT_NAME="workload-identity-sa"
export SERVICE_ACCOUNT_ISSUER="https://uksouth.oic.prod-aks.azure.com/2c53c94e-226b-4995-8bdb-396102bca715/636e796a-9e62-4004-844d-7b1ec6566180/" 
```

- [ ]  Create a Kubernetes service account

```
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata:
  annotations:
    azure.workload.identity/client-id: ${APPLICATION_CLIENT_ID:-$USER_ASSIGNED_IDENTITY_CLIENT_ID}
  name: ${SERVICE_ACCOUNT_NAME}
  namespace: ${SERVICE_ACCOUNT_NAMESPACE}
EOF
```

- [ ] Establish federation between service account and managed idenity

```
az identity federated-credential create \
  --name "kubernetes-federated-credential" \
  --identity-name "${USER_ASSIGNED_IDENTITY_NAME}" \
  --resource-group "${RESOURCE_GROUP}" \
  --issuer "${SERVICE_ACCOUNT_ISSUER}" \
  --subject "system:serviceaccount:${SERVICE_ACCOUNT_NAMESPACE}:${SERVICE_ACCOUNT_NAME}"
```

If everything was done correctly, you should be able to see this in Azure portal:

![image.png](/.attachments/image-19ff2303-bd1b-4a02-89b5-16587742fe15.png)

- [ ] Deploy sample workload

```
export KEYVAULT_URL="$(az keyvault show -g ${RESOURCE_GROUP} -n ${KEYVAULT_NAME} --query properties.vaultUri -o tsv)"
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: quick-start
  namespace: ${SERVICE_ACCOUNT_NAMESPACE}
  labels:
    azure.workload.identity/use: "true"
spec:
  serviceAccountName: ${SERVICE_ACCOUNT_NAME}
  containers:
    - image: ghcr.io/azure/azure-workload-identity/msal-go
      name: oidc
      env:
      - name: KEYVAULT_URL
        value: ${KEYVAULT_URL}
      - name: SECRET_NAME
        value: ${KEYVAULT_SECRET_NAME}
  nodeSelector:
    kubernetes.io/os: linux
EOF
```

- [ ] Validate the pod output. The application should be failing, because you haven't enabled access to the Keyvault. After you add RBAC entry to the keyvault, it should start working 


``` 
kubectl logs -f quick-start

I0425 01:05:21.381622       1 main.go:63] "successfully got secret" secret="test"
I0425 01:06:21.446601       1 main.go:63] "successfully got secret" secret="test"
I0425 01:07:21.473326       1 main.go:63] "successfully got secret" secret="test"
I0425 01:08:21.532453       1 main.go:63] "successfully got secret" secret="test"
I0425 01:09:21.570036       1 main.go:63] "successfully got secret" secret="test"
I0425 01:10:21.638092       1 main.go:63] "successfully got secret" secret="test"

```



