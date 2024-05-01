# Create your free Azure account. Go to URL:

        Go to URL and register your free account. You should get 200$ USD free credit. 
        https://azure.microsoft.com/en-us/free/

# Task1:

- [ ] Create resource group pa193 in any region

- [ ] Spinup virtual machine. 
  - name -- vm1
  - image -- ubuntu server 20.04 
  - size -- choose cheapest possible
  - authenticate -- preferably use your own SSH key
  - enable System assigned managed identity
  - enable integration with Azure AD

- [ ] login to the virtual machine using Putty or similar terminal
  - you may need to convert the key to the putty .ppk using puttygen

OPTIONAL
- [ ] Restrict access to the VM to your IP address.


# Task2

## Preparation:
- [ ] Install python libs on your VM.  

            
        sudo apt-get update -y
        sudo apt-get install python3 python3-pip -y
        sudo pip install --upgrade pip

        sudo pip install azure-cli azure-identity azure-keyvault-secrets azure-keyvault-certificates
        ### FIX BUG IN pyopenssl 19.0
        sudo pip3 install pyOpenSSL --upgrade 

        
        #clone repo with sample code
        git clone https://dev.azure.com/lumirhonus/pa193/_git/nginx-docker


- [ ] Create azure keyvault in pa193 resource group
  - Name = pa193-keyvault-${YOUR_NAME}
  - Enable Azure role-based access control
  - Initially enable access from all networks

- [ ] Create sample secret in the keyvault
  - name test, value test
  - you need to have Keyvault administrator role assigned, otherwise you cannot add secret

## Test Managed identity 
- [ ] Authenticate via Managed Identity 
  - Assign most appropriate permission to your VM to access the keyvault
  - Validate using script managed_identity.py (update script to match your keyvault)

## Test using low level CURL methods:
  -  `curl 'http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fvault.azure.net' -H Metadata:true`
  - `curl 'https://<YOUR-KEY-VAULT-URL>/secrets/<secret-name>?api-version=2016-10-01' -H "Authorization: Bearer <ACCESS TOKEN>"`





## Optional

## - [ ] Create service principal 
   - register application "demo-app-${YOUR NAME}")

## Test Service principal  
- [ ] Authenticate via Managed Identity 
  - Assign most appropriate permission to your service principal(application) to access the keyvault
  - Validate using script service_principal.py

## Optional task:

- [ ] Create private link for the keyvault. Connect to the local service only. 


# Task3

- [ ] create self-signed certificate in Azure Keyvault

- [ ] install docker on your jump server

  - `sudo apt install docker.io`
  - allow azureuser to run docker 

- [ ] clone https://dev.azure.com/lumirhonus/pa193/_git/nginx-docker

  - finish the script `download_cert.py` that will download certificate from Keyvault and copy to the disk 

- [ ] test locally -- 


       ### BUILD docker
       docker build . --tag mynginx

       ### managed identity
       docker run -p 443:443 mynginx:latest

       


- [ ] validate certificate 

      ### curl https://localhost -k -vvv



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



