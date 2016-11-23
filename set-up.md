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