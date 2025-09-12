### Setting up github SSH 

1. Take note of your SSH access text in your repo 
<br>

<img width="400" height="387" alt="image" src="https://github.com/user-attachments/assets/7b812085-c12d-42a8-bd2d-c80546e04d7a" />

<br>

2. Get super user and create SSH keys

``sudo su`` -> Gets super user

``ssh-keygen -t ed25519 -C "louis.mattiolo@mymail.champlain.edu"`` -> Creates SSH keys with ed25519 algorithm for my school account. 
> Note when doing this lab we migrated over to new VM's which are not fully setup yet you may need to run an apt update along with an upgrade to openssh-client and server ``sudo apt upgrade openssh-client openssh-server``

3. When you're prompted "Enter a file in which to save the key" press Enter to accept
the default file location. Enter a passphrase. 

This will create the "/root/.ssh" directory and save your keys to the file "id_ed25519"
> Note that GitHub will not accept an empty passphrase 

4. Make sure SSH agent is running 
   
``eval"$(ssh-agent-s)"`` -> checks if SSH agent is running
<br>

<img width="284" height="70" alt="image" src="https://github.com/user-attachments/assets/66940fe1-c18e-4d1b-b5ef-febace205eb9" />

5. Add your SSH private key to the ssh-agent.  

``ssh-add /root/.ssh/id_ed25519``  
<br>

<img width="658" height="89" alt="image" src="https://github.com/user-attachments/assets/fa7f4b10-d51c-438e-8e95-d3aa4abc012b" />
<br>

6. Print your key and copy it to your clipboard (including email address)

``cat /root/.ssh/id_ed25519.pub``

7. Go to Github and click on settings in the top right corner. Go to SSH and GPG keys in the left menu 

<br>

<img width="244" height="593" alt="image" src="https://github.com/user-attachments/assets/6771fc5d-73e0-4f39-a627-dc92c7e98a10" />

<br>

8. Click on new SSH key Pick a title and Choose the "Authentication Key" option and add the key

<img width="1266" height="518" alt="image" src="https://github.com/user-attachments/assets/204872b3-bab7-4104-9b56-ff218eecdbd6" />



9. Test your SSH connection to Github

``ssh -T git@github.com`` 
<br>

<img width="800" height="178" alt="image" src="https://github.com/user-attachments/assets/963dc9cf-a5b7-41fa-97cc-9a69f1c9ac1b" />

<br>


***
### Using Git

1. Clone your repo 

``git clone <Your Repo SSH Link>`` 

2. Now your Github repo should have a folder you can list it with ls

3. File commit

``git commit -m "Upload test file" -> attempts a commit with the note "Upload test file"

4. Git add

``git add.`` -> adds every new file and changed file to commit 

5. Git push 

``git push`` -> pushes to repo 




