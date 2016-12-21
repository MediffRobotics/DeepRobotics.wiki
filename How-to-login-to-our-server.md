```
server url: cmput466.top  
server ip: 162.246.157.146 
``` 

1. [Generate your ssh key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)  
2. Add your public key to authorized key list on our server 
3. ssh to the server  

      >  ssh ubuntu@cmput466.top  
      >  cd ~/.ssh  
      >  nano authorized_keys 
  
      add generated key to above file 


4. Generate public key in a new machine:  
      > ssh-keygen -t rsa  
      > cd ~/.ssh/  
      > eval "(ssh-agent -s)"  
      > ssh-add ~/.ssh/id_rsa  
 


 
 