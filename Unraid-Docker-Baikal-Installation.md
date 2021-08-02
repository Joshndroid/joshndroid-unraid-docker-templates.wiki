This Unraid Docker Installation guide will mostly assume a few things;
1.	You have docker enabled within Unraid
2.	You have enabled community apps within Unraid
3.	You have enabled within settings the ability to utilize dockerhub for search results (see settings within apps tab)
4.	OPTIONAL - You have a reverse proxy container and network to allow for certificate handling & SSL connections
Installation Note – You can change the tag within the repo in the later steps to one that is suitable for your setup. See here for further https://github.com/ckulka/baikal-docker
Further installation Note – If you’re choosing to utilise an external database such as mariadb, please ensure that you set this up correctly in that a database and user are all created as well as the network both Baikal and the mysql database are on in order for Baikal to connect and function correctly.
With that in mind, the installation of Baikal is rather simple once you have the above setup.
5.	Head over to apps and search for Baikal
6.	Click to begin the installation of Baikal within the search result. (The repo is ckulka/baikal)
7.	Set the toggle on the right in the template as ‘advanced view’ (It defaults to basic view)
8.	Check that your satified with the tag that is being placed within your docker repo line to ensure your pulling the right version that you want. See here for further tags and their update history https://hub.docker.com/r/ckulka/baikal/tags?page=1&ordering=last_updated
9.	Set your ‘Icon URL’ as https://github.com/sabre-io/sabre.io/blob/master/source/img/baikal.png?raw=true (This will provide you with the Baikal logo)
10.	Set your ‘WebUI’ as http://[IP]:[PORT:80]/ (This could be changed to whatever suits your local server port requirements - see below)
11.	Set ‘Extra Parameters’ as --restart=always
12.	Set your network type as needed (OPTIONAL - Set network type as your network that you utilize for your SSL certs (for me its proxnetwork).)
13.	Add in your static IP address that you will utilize for Baikal. (It makes it easier to get to your hosted instance)
14.	Add in a ‘path’ as;
* •	Name – Config
* •	Container Path - /var/www/baikal/config
* •	Host Path - /mnt/user/appdata/baikal/config (this could be changed to whatever suits your local server path requirements if your appdata path is different)
* •	Default Value - /mnt/user/appdata/baikal/config (see above)
* •	Acccess Mode – Read/Write
* •	Description – Container Path: /var/www/baikal/config
15.	Add in a ‘path’ as;
•	Name – Specific
•	Container Path - /var/www/baikal/Specific
•	Host Path - /mnt/user/appdata/baikal/specific (this could be changed to whatever suits your local server path requirements if your appdata path is different)
•	Default Value - /mnt/user/appdata/baikal/specific (see above)
•	Acccess Mode – Read/Write
•	Description – Container Path: /var/www/baikal/Specific
16.	Now add in a ‘port’ as;
•	Name – Port
•	Container Port – 80
•	Host Port – 80 (this could be changed to whatever suits your local server port requirements if your 80 is already in use)
•	Default Value – 80 (this could be changed to whatever suits your local server port requirements - as above)
•	Connection Type – TCP
•	Description – Container Port: 80
17.	Click apply to download/install the container.
20.	Start your Baikal docker container
21.	OPTIONAL – Head over to your SSL cert provider container of choice and set-up as necessary to server certs to your Baikal instance for your domain.
22.	Head over to your webUI or domain and start the admin creation process.
23.	You have the choice within the steps to utilise the sqlite database or an external mysql (such as mariadb). Just make sure your mysql database is on the same network as your Baikal server so you can easily access it. If your choosing to go the mysql method like I did you will need to conduct further setup within the mysql docker/installation in order for Baikal to function correctly.