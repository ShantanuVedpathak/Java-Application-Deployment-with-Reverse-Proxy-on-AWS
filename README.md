# Java Application Deployment with Reverse Proxy on AWS

## Introduction

This project demonstrates how to deploy a Java-based application on AWS with a secure and scalable architecture. It uses Amazon EC2 for hosting the application and Nginx as a reverse proxy to efficiently manage and route incoming traffic. The setup also integrates Amazon RDS for reliable and scalable data storage, ensuring high availability of the application’s database. The reverse proxy enhances performance, security, and load handling, while SSL and domain configuration add an extra layer of protection. Overall, this project presents a robust, production-ready deployment approach for Java applications in the cloud.

## Objective 

Deploy a Java-based Student Registration Web Application on AWS with proper 
database integration and secure reverse proxy access using open-source tools.

## Architecture Overview

```
User (Internet)
      │
      ▼  HTTP :80
┌─────────────────┐
│   Proxy Server  │  ← Public EC2 (Nginx)
│  (Nginx)        │      Security Group: Allow 80 from 0.0.0.0/0
└────────┬────────┘
         │ HTTP :8080 (internal only)
         ▼
┌─────────────────┐
│ Backend Server  │  ← Private EC2 (Java + Tomcat)
│ (Tomcat :8080)  │      Security Group: Allow 8080 ONLY from Proxy SG
└────────┬────────┘
         │ MySQL :3306 (internal only)
         ▼
┌─────────────────┐
│   Amazon RDS    │  ← MySQL Database
│   (MySQL)       │      Security Group: Allow 3306 ONLY from Backend SG
└─────────────────┘
```

## Requirents

1. EC2 (Amazon Linux) - Proxy server
    (Security Group - allow 80 only)
2. EC2 (Ubuntu) - Backend Server 
    (Security Group - allow 8080 only)
3. RDS (MySQL) - Database 
    (Security Group - allow 3306 only)

## Step 1 - Copy files from local to remote server 
```
scp -i my-key.pem student.war mysql-connector.jar ubuntu@54.81.182.33:/home/ubuntu/
```
## Step 2 - Install Java on Backend EC2 Machine (Ubuntu)

```
sudo apt update -y
sudo apt install -y openjdk-17-jdk

# Verify
java -version
```

## Step 3 - Install Tomcat On backend EC2 (Ubuntu)
```
# Download Tomcat 9
sudo wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.115/bin/apache-tomcat-9.0.115.tar.gz

# Extract and rename
sudo tar -xvzf apache-tomcat-9.0.115.tar.gz
sudo mv apache-tomcat-9.0.115 tomcat9

# Set permissions
sudo chmod -R 755 /opt/tomcat9
```
## Step 4 - Place the copied files

```
# Place the connector
cp /home/ubuntu/mysql-connector.jar /opt/tomcat9/lib/

# Place the application 
cp /home/ubuntu/student.war /opt/tomcat9/webapps/
```

```
# Start Tomcat
sudo /opt/tomcat9/bin/shutdown.sh
sudo /opt/tomcat9/bin/startup.sh

# Verify
curl http://localhost:8080
```
## Step 5 - Install MySQL locally

```
sudo apt install -y mysql-server

# Start MySQL
sudo systemctl start mysql
sudo systemctl enable mysql
```
```
mysql -h studentdb.ce5yqicqc9rp.us-east-1.rds. amazonaws.com -u admin -p -e "CREATE DATABASE IF NOT EXISTS studentdb; USE studentdb; DROP TABLE IF EXISTS students; CREATE TABLE students (student_id INT NOT NULL AUTO_INCREMENT, student_name VARCHAR(100) NOT NULL, student_addr VARCHAR(255), student_age INT, student_qual VARCHAR(100),student_percent FLOAT, student_year_passed INT, PRIMARY KEY (student_id));"
# Enter password: Admin1234
```
## Step 6 - MySQL RDS Setup
```
sudo vim /opt/tomcat9/conf/context.xml
```
```
# Paste the following content

<?xml version="1.0" encoding="UTF-8"?>
<Context>
    <WatchedResource>WEB-INF/web.xml</WatchedResource>
    <WatchedResource>${catalina.base}/conf/web.xml</WatchedResource>
    <Resource name="jdbc/TestDB"
              auth="Container"
              type="javax.sql.DataSource"
              username="admin"
              password="Admin1234"
              driverClassName="com.mysql.jdbc.Driver"
              url="jdbc:mysql://studentdb.ce5yqicqc9rp.us-east-1.rds. amazonaws.com:3306/studentdb"/>
</Context>
```

![](img/Screenshot%20(163).png)

### Restart the tomcat 
```
sudo /opt/tomcat9/bin/shutdown.sh
sudo /opt/tomcat9/bin/startup.sh
```
## Step 7 - Setup Nginx Reverse Proxy on Proxy EC2 in Amazon Linux
* ssh into the proxy server

### Install and start nginx  
```
sudo yum update -y
sudo yum install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
```

### Configure the Nginx as a reverse proxy
```
sudo vim /etc/nginx/nginx.conf
```

```
# Inside the existing server { } block, add this location block:

location /student/ {
    proxy_pass         http://<Backend-Private-IP>:8080/student/;
    proxy_set_header   Host              $host;
    proxy_set_header   X-Real-IP         $remote_addr;
    proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header   X-Forwarded-Proto $scheme;
}
```

![](img/Screenshot%20(167).png)

### Test and reastart Nginx
```
# Test configuration syntax
sudo nginx -t

# Restart Nginx to apply changes
sudo systemctl restart nginx
```
### Hit this link on browser
```
http://<proxy-public-ip>/student/viewStudents
```
```
http://98.93.230.253/student
http://98.93.230.253/student/viewStudents
```
## Output
* Website 

![](img/Screenshot%20(169).png)

![](img/Screenshot%20(168).png)

* Database storing the Data

![](img/Screenshot%20(171).png)
