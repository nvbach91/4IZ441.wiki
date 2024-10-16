# Apache Jena Fuseki installation guide (version 5.2.0)

Please follow these steps to install Apache Jena Fuseki in your computer

## Method 1 - As a standalone server
- Download **Apache Jena Fuseki 5.2.0** from https://jena.apache.org/download/ (select the zip binary distribution) and extract to `C:\apache-jena-fuseki-5.2.0`
  - [screenshot](https://github.com/user-attachments/assets/93c7bff0-c73d-418a-815b-09d539047ac2)
- Download **Oracle OpenJDK 23** from https://jdk.java.net/23/ and extract to `C:\openjdk-23`
  - [screenshot](https://github.com/user-attachments/assets/176a6d9c-87d1-4cbc-8008-ddfb19eadfab)
- Open `cmd` and run the following commands to run Fuseki (or put them in a `.bat` file for quick start next time)
```cmd
:: put Java on PATH
:: (if you have other Java versions, make sure to remove it from PATH first)
set PATH=%PATH%;C:\openjdk-23\bin
:: run Fuseki server
C:\apache-jena-fuseki-5.2.0\fuseki-server.bat
```
- Apache Jena Fuseki is running
```cmd
11:30:14 INFO  Server          :: Apache Jena Fuseki 5.2.0
11:30:14 INFO  Config          :: FUSEKI_HOME=C:\utilities\apache-jena-fuseki-5.2.0\.
11:30:14 INFO  Config          :: FUSEKI_BASE=C:\utilities\apache-jena-fuseki-5.2.0\run
11:30:15 INFO  Config          :: Shiro file: file://C:\utilities\apache-jena-fuseki-5.2.0\run\shiro.ini
11:30:15 INFO  Server          ::   Memory: 1,2 GiB
11:30:15 INFO  Server          ::   Java:   23
11:30:15 INFO  Server          ::   OS:     Windows 11 10.0 amd64
11:30:15 INFO  Server          ::   PID:    23228
11:30:15 INFO  Server          :: Started 2024/10/16 11:30:15 SEL─î on port 3030
```
- Open http://localhost:3030/ to access Apache Jena Fuseki's UI

![image](https://github.com/user-attachments/assets/a6531c10-6a61-4980-98e9-8ff81e4e755e)


## Method 2 - As web app via Tomcat container
- Download **Apache Jena Fuseki 5.2.0** from https://jena.apache.org/download/ (select the WAR binary distribution)
  - [screenshot](https://github.com/user-attachments/assets/ca54402a-e202-45f4-a032-89863fae6c46)
- Download **Oracle OpenJDK 23** from https://jdk.java.net/23/ and extract to `C:\openjdk-23`
  - [screenshot](https://github.com/user-attachments/assets/176a6d9c-87d1-4cbc-8008-ddfb19eadfab)
- Download **Apache Tomcat 11.0.0** from https://tomcat.apache.org/download-11.cgi and extract to `C:\apache-tomcat-11.0.0`
  - [screenshot](https://github.com/user-attachments/assets/14f19abe-4b2b-4f29-b312-268381bb3d5e)
- Open `cmd` and run the following commands to run Tomcat (or put them in a `.bat` file for quick start next time)
```cmd
:: set environment variables
set JAVA_HOME=C:\openjdk-23
set JRE_HOME=
set CATALINA_HOME=C:\apache-tomcat-11.0.0
:: run Tomcat
C:\apache-tomcat-11.0.0\bin\startup.bat
```
- Tomcat is started
```cmd
16-Oct-2024 00:35:51.815 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server version name:   Apache Tomcat/11.0.0
16-Oct-2024 00:35:51.818 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server built:          Oct 3 2024 17:00:16 UTC
16-Oct-2024 00:35:51.818 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server version number: 11.0.0.0
16-Oct-2024 00:35:51.819 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Name:               Windows 11
16-Oct-2024 00:35:51.819 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Version:            10.0
16-Oct-2024 00:35:51.819 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Architecture:          amd64
16-Oct-2024 00:35:51.820 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Java Home:             C:\openjdk-23
16-Oct-2024 00:35:51.820 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Version:           23+37-2369
16-Oct-2024 00:35:51.820 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Vendor:            Oracle Corporation
16-Oct-2024 00:35:51.820 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_BASE:         C:\apache-tomcat-11.0.0
16-Oct-2024 00:35:51.821 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_HOME:         C:\apache-tomcat-11.0.0
.
.
.
16-Oct-2024 00:35:56.658 INFO [main] org.apache.coyote.AbstractProtocol.start Starting ProtocolHandler ["http-nio-8080"]
16-Oct-2024 00:35:56.675 INFO [main] org.apache.catalina.startup.Catalina.start Server startup in [4556] milliseconds
```
- Open file `C:\apache-tomcat-11.0.0\conf\tomcat-users.xml` in a text editor and add the following roles and user
```xml
...
  <role rolename="tomcat"/>
  <role rolename="manager-gui"/>
  <user username="tomcat" password="tomcat" roles="tomcat,manager-gui"/>
...
```
- Open http://localhost:8080/ and click on `Manager App` button

![image](https://github.com/user-attachments/assets/9066651a-8fa4-4366-a175-c4bfb424c9a4)

- Login using the user credentials that you created in the file `C:\apache-tomcat-11.0.0\conf\tomcat-users.xml` (tomcat/tomcat)
- DO THIS STEP ONLY ONCE! Under section `Deploy` / `WAR file to deploy`, choose the downloaded WAR file from the first step and click `Deploy`

![image](https://github.com/user-attachments/assets/ac3925b1-44ec-4bf7-b58e-b2edb3bdbf3d)

- After that you should see `/jena-fuseki-war-5.2.0` in the `Applications` table

![image](https://github.com/user-attachments/assets/5807f24b-f9a9-4165-b416-5ed8e207e044)

- That's where Apache Jena Fuseki's UI is running

![image](https://github.com/user-attachments/assets/2ff605eb-1039-42af-b6ea-33e048493e47)

- Have fun with RDF!
