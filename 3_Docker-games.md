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

