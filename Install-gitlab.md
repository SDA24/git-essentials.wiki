**To change the server’s SSH port:**  

Open `/etc/ssh/sshd_config` with your editor, and change the SSH port:

`Port = 1234`

**Save the file and restart the SSH service:**

`sudo systemctl restart ssh`


***

**Create a directory for the volumes:**  
`sudo mkdir -p /srv/gitlab`  

You can append the GITLAB_HOME environment variable to your shell’s profile:  
Bash: `~/.bash_profile`  
ZSH: `~/.zshrc`  


***
