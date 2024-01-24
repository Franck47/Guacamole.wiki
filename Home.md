
####scan open port

ss -tulpn


####install 

apt update

`apt install -y build-essential \`
`	libcairo2-dev \`
`	libjpeg62-turbo-dev \`
`	libpng-dev \`
`	libtool-bin \`
  `      uuid-dev \`
	libossp-uuid-dev \
	libavcodec-dev \
	libavformat-dev \
	libavutil-dev \
	libswscale-dev \
        freerdp2-dev \
	libpango1.0-dev \
	libssh2-1-dev \
	libvncserver-dev \
	libtelnet-dev \
	libwebsockets-dev \
	libssl-dev \
	libvorbis-dev \
	libwebp-dev \
	libpulse-dev



VER=1.5.4

wget https://downloads.apache.org/guacamole/$VER/source/guacamole-server-$VER.tar.gz



cd guacamole-server-$VER

 
mv guacamole-server-$VER /var/guacamole
cd /var/guacamole 

mv guacamole-server-$VER /var/guacamole


./configure --with-systemd-dir=/etc/systemd/system/ --disable-guacenc
make
make install

systemctl daemon-reload

systemctl enable --now guacd

systemctl status guacd

ss -altnp | grep :4822


echo "deb http://deb.debian.org/debian/ bullseye main" > /etc/apt/sources.list.d/bullseye.list 

apt update
apt install tomcat9 tomcat9-admin tomcat9-common tomcat9-user -y

##Remove the Debian 11 repos;

sed -i 's/^/#/' /etc/apt/sources.list.d/bullseye.list 

ss -altnp | grep :8080

ufw allow 8080/tcp

mkdir /etc/guacamole

VER=1.5.4

wget \
https://downloads.apache.org/guacamole/$VER/binary/guacamole-$VER.war \
-O /etc/guacamole/guacamole.war

ln -s /etc/guacamole/guacamole.war /var/lib/tomcat9/webapps/

systemctl restart tomcat9 guacd

mkdir /etc/guacamole/{extensions,lib}

echo "GUACAMOLE_HOME=/etc/guacamole" >> /etc/default/tomcat9
If you build Tomcat from Tomcat source, then;

echo "GUACAMOLE_HOME=/etc/guacamole" >> /etc/profile.d/tomcat9.sh

cat > /etc/guacamole/guacamole.properties << EOL

guacd-hostname: 127.0.0.1
guacd-port: 4822
user-mapping:   /etc/guacamole/user-mapping.xml
auth-provider:  net.sourceforge.guacamole.net.basic.BasicFileAuthenticationProvider



ln -s /etc/guacamole /usr/share/tomcat9/.guacamole


echo -n password | openssl md5
###Output example
MD5(stdin)= 5f4dcc3b5aa765d61d8327deb882cf99


vim /etc/guacamole/user-mapping.xm


######### Fichier de configurarion en ajouter le Mdp et la machine Linux ou Windows Client
    `<user-mapping>`
        
    `<!-- Per-user authentication and config information -->`

    `<!-- A user using md5 to hash the password`
         `guacadmin user and its md5 hashed password below is used to `
             `login to Guacamole Web UI-->`
    `<authorize `
            `username="guacadmin"`
            `password="5f4dcc3b5aa765d61d8327deb882cf99"`
            `encoding="md5">`

        `<!-- First authorized Remote connection -->`
        `<connection name="Ubuntu 22">`
            `<protocol>ssh</protocol>`
            `<param name="hostname">192.168.58.37</param>`
            `<param name="port">22</param>`
        `</connection>`

        `<!-- Second authorized remote connection -->`
        `<connection name="Windows 10">`
            `<protocol>rdp</protocol>`
            `<param name="hostname">192.168.56.121</param>`
            `<param name="port">3389</param>`
            `<param name="username">kifarunix</param>`
            `<param name="ignore-cert">true</param>`
        `</connection>`

    `</authorize>`

`</user-mapping>`

############




systemctl restart tomcat9 guacd


#### apache reverse proxy et certbot

 apt-get install certbot python3-certbot-apache

certbot certonly --standalone --preferred-challenges http -d 


apt-get install apache2

systemctl enable apache2

a2enmod proxy proxy_wstunnel proxy_http ssl rewrite

nano /etc/apache2/sites-available/guacamole.conf

`<VirtualHost *:80>`
   `ServerName `
   `Redirect permanent / https://guaca.it-connect.tech/`
`</VirtualHost>   `

   `DocumentRoot /var/www/html`
   `<Directory "/var/www/html">`
        `AuthType Basic`
        `AuthName "Restricted Content"`
        `AuthUserFile /etc/apache2/.htpasswd`
        `Require valid-user`
    `</Directory>`

`<VirtualHost *:443>`
   `ServerName `
   
   `SSLEngine On`
   `SSLCertificateFile /etc/letsencrypt/live//fullchain.pem`
   `SSLCertificateKeyFile /etc/letsencrypt/live//privkey.pem`

   `ProxyPass / http://127.0.0.1:8080/ flushpackets=on`
   `ProxyPassReverse / http://127.0.0.1:8080/`

   `<Location /websocket-tunnel>`
      `Order allow,deny`
      `Allow from all`
      `ProxyPass ws://127.0.0.1:8080/websocket-tunnel`
      `ProxyPassReverse ws://127.0.0.1:8080/websocket-tunnel`
   `</Location>`

`</VirtualHost>`



a2ensite guacamole.conf
apachectl configtest
systemctl restart apache2

htpasswd /etc/apache2/.htpasswd admin

nano /etc/tomcat9/server.xml

`   #<Host name="localhost"  appBase="webapps"`
   `#         unpackWARs="true" autoDeploy="true">`


`<Valve className="org.apache.catalina.valves.RemoteIpValve"`
    `internalProxies="127.0.0.1"`
    `remoteIpHeader="x-forwarded-for"`
    `remoteIpProxiesHeader="x-forwarded-by"`
    `protocolHeader="x-forwarded-proto" />`



systemctl restart tomcat9


###### Configure firewall
apt update
apt upgrade

apt install ufw

reboot


### see the firewall status
ufw status

#####Bloc port ssh 
`ufw deny 22`





