`.htaccess`

<IfModule mod_rewrite.c><br />
  RewriteEngine On<br />
  # !IMPORTANT! Set your RewriteBase here and don't forget trailing and leading<br />
  #  slashes.<br />
  # If your page resides at<br />
  #  http://www.example.com/mypage/test1<br />
  # then use<br />
  # RewriteBase /mypage/test1/<br />
  RewriteBase /<br />
  RewriteCond %{REQUEST_FILENAME} !-f<br />
  RewriteCond %{REQUEST_FILENAME} !-d<br />
  RewriteRule ^(.*)$ index.php?/$1 [L]<br />
</IfModule><br />

<IfModule !mod_rewrite.c><br />
  # If we don't have mod_rewrite installed, all 404's<br />
  # can be sent to index.php, and everything works as normal.<br />
  # Submitted by: ElliotHaughin<br />

  ErrorDocument 404 /index.php<br />
</IfModule><br />

