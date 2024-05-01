## 1. create self-signed certificate in Azure Keyvault

* In the KeyVault, generate new certificate

## 2. install docker on your jump server

* `sudo apt install docker.io`
* `allow azureuser to run docker`

## 3. open folder task3 

* finish the `download_cert.py` script that will download certificate from Keyvault and copy it to the disk.
* Read the documentation here -- https://learn.microsoft.com/en-us/azure/key-vault/secrets/quick-create-python?tabs=azure-cli
* hint = all python libraries are already included, you really don't need to add any other :)

## 4. test locally -- 

       ### BUILD docker
       docker build . --tag mynginx

       ### run the docker image
       docker run -p 443:443 mynginx:latest &


## 5. validate that NGINX responds

      ### curl https://localhost -k -vvv

