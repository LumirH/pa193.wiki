# Create your free Azure account. Go to URL:

        Go to URL and register your free account. You should get 200$ USD free credit. 
        https://azure.microsoft.com/en-us/free/

#Task1:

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