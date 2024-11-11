Configure **multiple** database **connections**:

If, for any reason, you **wish** to switch back to **single database connection**:

`sudo docker exec -it gitlab editor /etc/gitlab/gitlab.rb`

`gitlab_rails['databases']['ci']['enable'] = false`

`sudo docker restart gitlab`