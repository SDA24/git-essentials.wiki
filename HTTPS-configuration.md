By **default**, **HTTPS** is **not enabled**. To enable HTTPS, you can:  

Manually configure **HTTPS** with your **own certificates**.  

**To enable HTTPS:**  

Set the **external_url** to your domain. **Note** the **https** in the URL:    

`Editor /etc/gitlab/gitlab.rb`   
`external_url "https://gitlab.example.com"`  
