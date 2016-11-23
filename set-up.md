## Getting started
### Recommends:
  We recommend using debian8 (or newer)<br>
  We recommend using apache2 (especially because you can install it with debian installation)<br>
  We recommend using phpmyadmin (just because you'll need to work with databases and this is way easier)<br>
  We recommend using Bannedcho (Because we guarantee fast support and open source for lifetime!)<br>

### Setting Up:
  Download this git as .zip and extract it to "/var/www/".<br>
  Now enter "/var/www" and rename "bannedcho-master" to [YourServerName]<br>
  using "mv bannedcho-master [YourServerName]".<br>
  
  From now on "bannedcho" is equal to [YourServerName]<br>
  
  Then change the rights of "/Bannedcho/"<br>
  using "chmod -R 777 /var/www/Bannedcho/".<br>
  This makes sure php etc. are allowed to write data (such as config.php or avatars [...]).<br>
  
  Enter "/bannedcho" and use "./requirements.sh" to install (hopefully) everything nssecary<br>
  in order to use bannedcho.<br>
  
#### Apache2 configuration
  Go to "/etc/apache2/sites-available"<br>
  Then create a file called "osu.ppy.sh*.conf*".<br>
  Here is an example for osu.ppy.sh.<b>conf</b><br>
> < VirtualHost *:80><br>
>   ServerName osu.ppy.sh<br>
>   ServerAlias osu.bannedcho.ml<br>
>   DocumentRoot /var/www/Bannedcho
>   DirectoryIndex /var/www/Bannedcho
> </ virtualServer><br>

  Here is an example for a.ppy.sh.<b>conf</b><br>
> < VirtualHost *:80><br>
>   ServerName osu.ppy.sh<br>
>   ServerAlias osu.bannedcho.ml<br>
>   ProxyPass "/" "http://127.0.0.1:4999/"<br>
>   ProxyPassReverse "/" "http://127.0.0.1:4999/"<br>
> < /VirtualHost><br>

  Here is an example for c.ppy.sh.<b>conf</b><br>
> < VirtualHost *:80><br>
>   ServerName c.ppy.sh<br>
>   ServerAlias c1.ppy.sh c.bannedcho.ml<br>
>   ProxyPass "/" "http://127.0.0.1:5001/"<br>
>   ProxyPassReverse "/" "http://127.0.0.1:5001/"<br>
> < /VirtualHost>

  Here is an example for if.ppy.sh.<b>conf</b><br>
> < VirtualHost *:80><br>
>   ServerName if.ppy.sh<br>
>   ServerAlias if.bannedcho.ml<br>
>   ProxyPass "/" "http://127.0.0.1:5000/"<br>
>   ProxyPassReverse "/" "http://127.0.0.1:5000/"<br>
> < /VirtualHost><br>

<br>
Use "a2ensite [filename]" for each of these files (osu.ppy.sh.conf, a.ppy.sh.conf, c.ppy.sh.conf, if.ppy.sh.conf)<br>

Then use "service apache2 reload" or "/etc/init.d/apache2 reload".<br>
<b>You are good to go now!</b><br>

#### PHP/website configuration
  There are two ways of configure the website.<br>
  The easy one and the awkward one.<br>
  Awkward:<br>
    Go to "/bannedcho/osu.ppy.sh/inc" and copy "config.sample.php" as "config.php"<br>
    Edit it and voila.<br>
  The easy way:<br>
    Visit osu.ppy.sh or [YourServerName].domain (don't forget to update your local hosts file)<br>
    And my 'VERY ADVANCED ULTRA SPECIAL EXTRA LIMITED SETUP' will be shown because there is no config.php 
    yet<br>
    Follow it's instructions<br>
    (And remember to delete or uncomment the content of "/osu.ppy.sh/inc/setup.php" because everybody could 
    change your "config.php" values!)<br>

#### Other configuration(s)
     Go to "bannedcho/config/" and configure "config.ini" with your favourite text editor <br>
     Go to "bannedcho/if.ppy.sh/" and configure "osuwebserver.py"<br>
     Go to "http://[YourServerName].domain/phpmyadmin" (if installed) and create a new database with the<br>
     name as in "config.php" and "config.ini"<br>
     <br>
     Go to "bannedcho/" and run "php ci-system/migrate.php" to make your database ready to go.<br>
     Go back to "bannedcho/config/" and use "ln -s ../a.ppy.sh/avatars/ avatars"<br>
     This is necessary if you want to start the servers with my shell script!<br>
# Start the servers!
  I created you "start_all_servers.sh" in "bannedcho/config" enter it and use<br>
  *"./start_all_servers.sh"* (or just "[pathToBannedcho]/config/start_all_servers.sh")<br>
  And your Bannedcho server is ready!<br>
  (To see if bannedcho is up use "ps -e | grep python" and stop it with "kill [id] [id2] [id3] [..,]"
   If you used "start_stop_servers.sh" the order of "ps -e | grep python" will be:<br>
   [ID0] Bancho<br>
   [ID1] Avatar<br>
   [ID2] Interface)<br>

# Thank you for choosing Bannedcho!