## 1. create self-signed certificate in Azure Keyvault

## 2. install docker on your jump server

  - `sudo apt install docker.io`
  - allow azureuser to run docker 

## 3. open folder task3 

  - finish the script `download_cert.py` that will download certificate from Keyvault and copy to the disk 

## 4. test locally -- 

       ### BUILD docker
       docker build . --tag mynginx

       ### managed identity
       docker run -p 443:443 mynginx:latest 


## 5. validate certificate 

      ### curl https://localhost -k -vvv

