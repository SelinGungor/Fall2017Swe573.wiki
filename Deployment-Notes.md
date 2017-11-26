see existing keys
Enter ls -al ~/.ssh to see if existing SSH keys are present:

create ssh key
ssh-keygen -t rsa -b 4096 -C “selingungor01@gmail.com”

see ssh keys
cat ~/.ssh/deepyou.pub 

 ssh root@docker.deepyou

ssh -i ~/.ssh/deepyou root@docker.deepyou

eval "$(ssh-agent -s)"

Host *
 AddKeysToAgent yes
 UseKeychain yes
 IdentityFile ~/.ssh/deepyou


ssh-copy-id root@docker.deepyou  




###### Create requirement.txt automatically

`pip install pipreqs`

`pipreqs /path/to/project`