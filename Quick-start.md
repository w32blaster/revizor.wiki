Here are few steps for you to quick start with Revizor.

## 1. Download Revizor

[Download](https://github.com/w32blaster/revizor/releases) the Revizor in the way you prefer. There are two options for you: **executable JAR** or **deployable WAR** files.

### 1.1 Executable JAR file

The easiest format is to get **Standalone JAR**, although it has narrow set of supported options.
To run Revizor using executable JAR need only to execute it using command:

```
java -jar revizor.jar
```

then it will be available for you in the address _http://localhost:8080/revizor_. If you need to specify the host name or IP of your server, you can use **host** option. The full command should look like this:

```
java -jar revizor.jar host=yourhostname.com
```

please refer to the full list of additional arguments on the **grails-standalone** plugin [home page](http://grails-plugins.github.io/grails-standalone/docs/manual/guide/running.html) (section **«Running the server»**).

### 1.2 Deployable WAR file

Another option is to use a WAR file with your server. This is recommended format for production use.

> Before the deploying Revizor, please modify the file _revizor-config.groovy_ coming with Revizor and change setting you need. This file should be placed in the `${userHome}/.revizor/` folder, where ${userHome} is the home folder of user holding server process.

Then, just deploy the **revizor.war** file to a container you prefer, for example, Apache Tomcat and you will be able to use in a few moments by address _http://localhost:8080/revizor_.

**Example**. Let's deploy Revizor to a Tomcat. Before deploying we need to put config file to user home of Tomcat. In order to find user under whom the Tomcat is running, we should type `ps aux | grep tomcat`.

```
[ilja@home tomcat]# ps aux | grep tomcat
tomcat   24086  0.8 11.6 12345788 3842468 ?    Sl   May20   9:16 /usr/bin/java {...}
ilja     30800  0.0  0.0 103244   868 pts/0    S+   10:29   0:00 grep tomcat
```
We can see, that Tomcat was run under **tomcat** user (obviously). Then, let's find his home directory:

```
[ilja@home tomcat]# echo ~tomcat
/usr/share/tomcat
```

Now we know, that `/usr/share/tomcat` is a home directory for Tomcat. Let's create the directory `.revizor` and copy config file to it.

```
[ilja@home tomcat]# mkdir /usr/share/tomcat/.revizor
[ilja@home tomcat]# cp revizor-config.groovy /usr/share/tomcat/.revizor
```

and then we can deploy WAR file as usually to Tomcat's `webapp` folder.

## 2. First login

After the first fresh installation, Revizor [creates](https://github.com/w32blaster/revizor/blob/master/grails-app/conf/BootStrap.groovy) one user **Admin**.

* **username**: `admin@admin.com`
* **password**: `admin123`

![Revizor sign in form](https://cloud.githubusercontent.com/assets/6038179/7745770/98e31786-ffa5-11e4-8f89-3e77e17b5b80.jpg)

_It is highly recommended to change these credentials after first login for security reasons!_

## 3. Add your first repository

If the database is empty, you will be redirected to the view **Add new repository**. Fill all the necessary fields to add your first repository (please, refer to the "[Clone Repository](https://github.com/w32blaster/revizor/wiki/Clone-a-repository)" article for details). Click the "Create" button. Depending on your repository size, this operation could take some time.

![Revizor add new repository](https://cloud.githubusercontent.com/assets/6038179/8092203/302a8790-0fb0-11e5-8e13-f8aa246b5c5e.png)

## 4. That's done.

That is all. Now you can add new users, browse the repository, create reviews, add new repositories and so on...
