First you need to add an admin user to your tomcat-config (should be found at /var/lib/tomcat7/conf/tomcat-users.xml) 
Please change this default-settings according to your setup.
 
```
<?xml version='1.0' encoding='utf-8'?>
<tomcat-users>
  <role rolename="manager-gui"/>
  <role rolename="tomcat"/>
  <role rolename="role1"/>
  <user username="tomcat" password="tomcat" roles="manager-gui"/>
  <user username="both" password="tomcat" roles="tomcat,role1"/>
  <user username="role1" password="tomcat" roles="role1"/>
</tomcat-users>
```

Now we are ready to start tomcat

```
sudo /etc/init.d/tomcat7 start
```

To deploy Sesame to your tomcat go to http://localhost:8080/manager/html and upload the files *openrdf-sesame.war* and *openrdf-workbench.war'*.