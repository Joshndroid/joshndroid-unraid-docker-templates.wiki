This Unraid Docker Installation guide will mostly assume a few things;
1.	You have docker enabled within Unraid
2.	You have enabled community apps within Unraid
3.	You have enabled within settings the ability to utilize dockerhub for search results (see settings within apps tab)
4.	OPTIONAL - You have a reverse proxy container and network to allow for certificate handling & SSL connections
With that in mind, the installation of Libreddit is rather simple once you have the above setup.
5.	Head over to apps and search for Libreddit
6.	Click to begin the installation of Libreddit within the search result. (The repo is spikecodes/libreddit)
7.	Set the toggle on the right in the template as ‘advanced view’ (It defaults to basic view)
8.	Set your ‘Icon URL’ as  https://github.com/spikecodes/libreddit/blob/master/static/logo.png?raw=true (This will provide you with the Libreddit logo)
9.	Set your ‘WebUI’ as http://[IP]:[PORT:8080]/ (This could be changed to whatever suits your local server port requirements - see below)
10.	Set ‘Extra Parameters’ as --restart=always
11.	Set your network type as needed (OPTIONAL - Set network type as your network that you utilize for your SSL certs (for me its proxnetwork).)
12.	Add in your static IP address that you will utilize for Libreddit. (It makes it easier to get to your hosted instance)
13.	Now add in a ‘port’ as;
•	Name – Port
•	Container Port – 8080
•	Host Port – 8080 (this could be changed to whatever suits your local server port requirements if your 8080 is already in use)
•	Default Value – 8080 (this could be changed to whatever suits your local server port requirements - as above)
•	Connection Type – TCP
•	Description – Container Port: 8080
14.	Click apply to download/install/start the container.
15.	OPTIONAL – Head over to your SSL cert provider container of choice and set-up as necessary to server certs to your Libreddit instance for your domain.