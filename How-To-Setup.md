Welcome to the clinic wiki!

- PHP version 5.3.28
- Apache 2
- Edit the file apache\conf\extra\httpd-xampp.conf and change the PHP directory paths
- Configure db settings in: C:\xampplite\htdocs\clinic\application\models\php\config.php
- Add this in httpd.conf:

	Alias /clinic "C:\xampp\htdocs\clinic"

	<Directory "C:/xampp/htdocs/clinic">

		DirectoryIndex index.cfm index.php index.htm

		AddHandler cgi-script .cgi .exe

		Options ExecCGI

		AllowOverride All

		Order allow,deny

		Allow from all

	`</Directory>`

- Install the MySQL ODBC Connector: mysql-connector-odbc-5.2.2-win32.msi