### Preparation:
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

### Test Managed identity 
- [ ] Authenticate via Managed Identity 
  - Assign most appropriate permission to your VM to access the keyvault
  - Validate using script managed_identity.py (update script to match your keyvault)

### Test using low level CURL methods:
  -  `curl 'http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fvault.azure.net' -H Metadata:true`
  - `curl 'https://<YOUR-KEY-VAULT-URL>/secrets/<secret-name>?api-version=2016-10-01' -H "Authorization: Bearer <ACCESS TOKEN>"`

### Optional

   - [ ] Create service principal 
   - register application "demo-app-${YOUR NAME}")

Test Service principal  
- [ ] Authenticate via Managed Identity 
  - Assign most appropriate permission to your service principal(application) to access the keyvault
  - Validate using script service_principal.py

## Optional task:

- [ ] Create private link for the keyvault. Connect to the local service only. 
