* First we need to make the directory that the server files will live in.
* `mkdir -p /var/www/drm && cd /var/www/drm`
* Now we need to install the dependacys
* `apt -y install php8.2 php8.2-{common,cli,gd,mysql,mbstring,bcmath,xml,fpm,curl,zip} mariadb-server nginx tar unzip git`
* Next We need to download the latest version form GitHub
* `curl -Lo server.zip https://github.com/Tdash2/PHP-DRM-System/releases/latest/download/server.zip`
* Now we can unzip the server files
* `unzip server.zip`
* Now set the premission of the webserver
* `chmod -R 777 /var/www/drm/*`
* Now move to the nginx config 
* `cd /etc/nginx/sites-enabled/`
* Now make the file called drm.config
* `nano drm.config`
* Now edit the provided confing it can be found [here](https://github.com/Tdash2/PHP-DRM-System/blob/main/Nginx.config) replace "drm.example.com" With your domain then save your files.
* Now you need to download certbot
* `sudo apt install -y certbot`
* Now create your ssl cert. Replace "drm.example.com" with your domain in the command. You also need to stop any webservers.
* `certbot certonly -d drm.example.com"
* Now you can start your webserver 
* `Systemctl start nginx`
* If you go to your domain you will get a 500 error as you don't have an my sql database setup to set it up enter mysql
* `mysql`
* Now make you user change 'somePassword' to a different password
* `CREATE USER 'key'@'127.0.0.1' IDENTIFIED BY 'somePassword';`
* Now make a database 
* `CREATE DATABASE actvationkeys;`
* Now add the key user to the new database
* `GRANT ALL PRIVILEGES ON actvationkeys.* TO 'key'@'127.0.0.1';`
* Now edit the /admin/config.php with the sql credentials and all other required values. 
* `nano /var/www/drm/admin/config.php`
* After that you now just need to download the latest database image
* `cd /var/www/drm/ && curl -Lo db.sql https://raw.githubusercontent.com/Tdash2/PHP-DRM-System/main/Upload%20To%20Mysql.sql`
* Now load that database to mysql
* `mysql actvationkeys< /var/www/drm/db.sql`
* Now you should be able to reload your webpage and login with the username "demo" and password "demo"
* To change the username and password run this command. Replace "new_username","new_name" and "new_password" With the login info you want to use.
* `mysql -e "USE actvationkeys; UPDATE users SET username = 'new_username', name = 'new_name', password = 'new_password' WHERE id = 2;"`
* To add another user use the command. Replace "new_username","new_name" and "new_password" With the login info you want to use.
* `mysql -e "USE actvationkeys; INSERT INTO users (username, password, name) VALUES ('new_username', 'new_password', 'new_name');"`
* To delete a user use the command. First start out by listing all users
* `mysql -e "USE actvationkeys; SELECT * FROM users;"`
* Replace "new_username" with the username you want to delete. 
* `mysql -e "USE actvationkeys;  DELETE FROM users WHERE username = 'new_username';"`
If you have any issues make an issue on Github.