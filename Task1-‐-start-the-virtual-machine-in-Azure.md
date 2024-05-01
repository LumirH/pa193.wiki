<img src="https://github.com/LumirH/pa193/assets/31672125/9b7ed2a5-be67-402b-b594-2940b25e3515" width="600">


## 1. Create resource group

* Find resource groups in the search bar. Click Create. 
* Choose region West Europe. 
* Name it pa193. 

<details>
<summary>Solution</summary>

![image](https://github.com/LumirH/pa193/assets/31672125/53646ab4-b219-4400-999c-55e79762deb1)
</details>

## 2. Create virtual network

* Create virtual network in your resource group. 

<details>
<summary>Solution</summary>

![image](https://github.com/LumirH/pa193/assets/31672125/91cad088-d055-47bd-bc0e-84bed053380d)
![image](https://github.com/LumirH/pa193/assets/31672125/6f5f4375-4ac0-49a9-80ba-a6a75abed38a)
</details>

## 3. Spinup virtual machine. 
  - name -- vm1
  - image -- ubuntu server 20.04 
  - size -- choose cheapest possible (1vcpu, 1gb RAM is enough for this exercise)
  - authenticate -- preferably use your own SSH key
  - enable System assigned managed identity
  - enable integration with Azure AD

<details>
  <summary>Solution</summary>

  <img src="https://github.com/LumirH/pa193/assets/31672125/8624dd23-1fe1-46bf-8d5e-fdb22c8175a0" />
</details>

## 4. Login to the virtual machine
* use Putty (or similar terminal)
* you need to convert the key from PEM to .ppk using puttygen

<details>
  <summary>Solution</summary>

* PuttyGen => Import Key => Save private key
* Putty => SSH => Auth => Credentials => Choose your PPK key

![image](https://github.com/LumirH/pa193/assets/31672125/bd6f2fa8-c002-4f15-ae7a-d2c8eb3dd0e0)

* Putty => Session => Fill IP => Connect 

![image](https://github.com/LumirH/pa193/assets/31672125/5f209103-43fb-4ead-839e-66cc55adf109)

* Login with username azureuser

</details>


## 5. Restricting access to your Virtual machine

If you have completed this task, look around in Azure portal. 
As bonus activity, restrict access to the virtual machine to your IP address.
