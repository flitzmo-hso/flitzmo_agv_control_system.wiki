
### Hot to install MySQL Server and Workbench:
https://dev.to/gsudarshan/how-to-install-mysql-and-workbench-on-ubuntu-20-04-localhost-5828
→ Watch the Version you downloaded and change path!

### (Alternatively for MySQL Server:
How to set up MySQL:
https://linuxhint.com/install_mysql_ubuntu_2004/)

### How to change Passwort Policy:
https://tecadmin.net/change-mysql-password-policy-level/

### Set Users at customer:
https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql-de


## Active MySQL Users (31.05.2021):
root 		→ PW: admin
flitzmoadmin 	→ PW: admin
testuser 	→ PW: testpw

### How to go to MySQL Commands in Terminal:
sudo mysql → PW: admin

### How to Create User:

```bash
CREATE USER 'flitzmoadmin'@'localhost' IDENTIFIED BY 'admin';
GRANT ALL PRIVILEGES ON *.* TO 'flitzmoadmin'@'localhost';
FLUSH PRIVILEGES;

CREATE USER 'testuser'@'localhost' IDENTIFIED BY 'testpw';
GRANT ALL PRIVILEGES ON *.* TO 'testuser'@'localhost';
FLUSH PRIVILEGES;
```

### If Setting up new VW:
1) Create the 5 schemes AGV, ERRORHANDLING, ORDER, STATISTIC, sys (if not already created)
2) Import the data dump

### How to Alter User:
```bash
ALTER USER 'user-name'@'localhost' IDENTIFIED BY 'NEW_USER_PASSWORD';
FLUSH PRIVILEGES;
```

### How to look for Password Policy settings:

```bash
SHOW VARIABLES LIKE 'validat%’;
https://dev.mysql.com/doc/refman/5.6/en/validate-password-options-variables.html
```

