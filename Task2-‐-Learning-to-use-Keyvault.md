
![image](https://github.com/LumirH/pa193/assets/31672125/e0dc0454-e660-4eb2-b1c3-da44a312bc02)

## 1. Install dependencies on your VM
            
        sudo apt-get update -y
        sudo apt-get install python3 python3-pip -y
        sudo pip install --upgrade pip

        sudo pip install azure-cli azure-identity azure-keyvault-secrets azure-keyvault-certificates
        ### FIX BUG IN pyopenssl 19.0
        sudo pip3 install pyOpenSSL --upgrade 

        #clone repo with sample code
        git clone https://github.com/LumirH/pa193


## 2. Create azure keyvault in your resource group

  - Name = pa193-keyvault-${YOUR_NAME}
  - Enable Azure role-based access control
  - Initially enable access from all networks

<details>
<summary>Solution</summary>

![image](https://github.com/LumirH/pa193/assets/31672125/c922589a-e97b-4ed5-a0c9-bb0a2e9813e4)
</details>


## 3. Create sample secret in the keyvault
  - name test, value test
  - you need to have correct authorization role assigned, otherwise you cannot manage or view secrets

<details>
<summary>Solution</summary>

First you need to click on Access control (IAM)
* Add => Role Assignment
* Choose Key Vault Secrets Officer

![image](https://github.com/LumirH/pa193/assets/31672125/4988984c-0ea8-4012-89b4-587e64feaf82)

* Click Members => Select Members

![image](https://github.com/LumirH/pa193/assets/31672125/d518d9e4-ace7-42a5-9fd4-70149ba5a35f)

Then you can finally create secret. 
* Secrets => Generate/Import => Create 

</details>

## 4. Test to downlod the secret using the Service principal 
   - App registrations => New registration
   - Name application "demo-app-${YOUR NAME}")
   - Create secret for the application, fill the value in the scripts/service_principal.py

   - execute script  python3 service_principal.py. 
     You should get:

    `Secret with name 'test' and value test was found.`
    
<details>
<summary>Solution</summary>

![image](https://github.com/LumirH/pa193/assets/31672125/c31f9c8e-6573-4dcd-b9c4-144830471247)

![image](https://github.com/LumirH/pa193/assets/31672125/03b2be3e-1cb7-4e93-ae3f-28815e82902c)

</details>

## 5. Test Managed identity 
  Authenticate via Managed Identity 
  - Assign most appropriate permission to your service principal(application) to access the keyvault
  - Validate using script service_principal.py

<details>
<summary>Solution</summary>

If it doesn't work, check if you have activated managed identity for your VM. 

* choose identity
* validate that system assigned identity is active

![image](https://github.com/LumirH/pa193/assets/31672125/01d714ea-51b5-4468-9d8c-342af5141abe)
</details>


## 6. Test to connect using low level CURL command:

  Get token:
  - `curl 'http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fvault.azure.net' -H Metadata:true`

  Use token to retrieve secret
  - `curl 'https://<YOUR-KEY-VAULT-URL>/secrets/<secret-name>?api-version=2016-10-01' -H "Authorization: Bearer <ACCESS TOKEN>"`

## 6. (Optional) Restrict ccess to the Keyvault to IP address of your Virtual machine

* You can achieve this by restricting IP address on your keyvault settings.

## 7. (Optional) Connect from VM to Keyvault using private link

* Create private link for the keyvault. This will connect from your virtual machine to the keyvault via private link. 

![image](https://github.com/LumirH/pa193/assets/31672125/ee73a506-19b4-42d0-946c-50c368693f29)

