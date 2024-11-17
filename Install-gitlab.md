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

`$GITLAB_HOME/data`	`/var/opt/gitlab`	**Stores application data.**  
`$GITLAB_HOME/logs`	`/var/log/gitlab`	**Stores logs.**  
`$GITLAB_HOME/config`	`/etc/gitlab`	**Stores the GitLab configuration files.**  


***

```yaml
version: '3.6'
services:
  gitlab:
    image: gitlab/gitlab-ee:<version>-ee.0
    container_name: gitlab
    restart: always
    deploy:
      resources:
        limits:
          cpus: 6
          memory: 6G
    hostname: 'gitlab.example.com'
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://gitlab.example.com:8929'
        gitlab_rails['gitlab_shell_ssh_port'] = 2424
    ports:
      - '192.168.167.24:8929:8929'
      - '192.168.167.24:443:443'
      - '192.168.167.24:2424:22'
    volumes:
      - '$GITLAB_HOME/config:/etc/gitlab'
      - '$GITLAB_HOME/logs:/var/log/gitlab'
      - '$GITLAB_HOME/data:/var/opt/gitlab'
    shm_size: '256m'

```


**In the same directory as docker-compose.yml, start GitLab:**  
`docker compose up -d`