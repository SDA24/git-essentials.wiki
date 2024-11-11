By **default**, **HTTPS** is **not enabled**. To enable HTTPS, you can:  

Manually configure **HTTPS** with your **own certificates**.  

**To enable HTTPS:**  

1. Set the **external_url** to your domain. **Note** the **https** in the URL:    

`Editor /etc/gitlab/gitlab.rb`  
search external_url.   
`external_url "https://gitlab.example.com"` 

2. **Disable** the **Let’s Encrypt** integration: 

`letsencrypt['enable'] = false`

3. **Create** the /etc/gitlab/ssl **directory** and **copy** your **key** and **certificate** there:

`‍‍‍sudo mkdir -p /etc/gitlab/ssl`

`sudo chmod 755 /etc/gitlab/ssl`

`sudo cp gitlab.example.com.key gitlab.example.com.crt /etc/gitlab/ssl/`

4. Specify the path:

`nginx['ssl_certificate'] = "/etc/gitlab/ssl/gitlab.example.com.crt"`

`nginx['ssl_certificate_key'] = "/etc/gitlab/ssl/gitlab.example.com.key"`

5. Reconfigure GitLab:

`sudo gitlab-ctl reconfigure`

6. Enable HSTS

`nginx['custom_nginx_config'] = "add_header Strict-Transport-Security 'max-age=31536000; includeSubDomains; preload' always;"`

`sudo gitlab-ctl reconfigure`