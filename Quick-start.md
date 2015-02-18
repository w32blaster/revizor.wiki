Here are few steps for you to quick start with Revizor.

## <i class="icon-download"></i> 1. Download Revizor

[Download](https://github.com/w32blaster/revizor/releases) the Revizor in the way you prefer. There are two options for you: **executable JAR** or **deployable WAR** files.

### 1.1 Executable JAR file

The easiest format is to get **Standalone JAR**.

 > Before running, please, modify the file <i class="icon-cog"></i> _revizor-config.groovy_ coming with Revizor and change necessary preferences you are interested in. This file should be in the same directory, as _revizor.jar_ file.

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

Another option is to use a WAR file with your server.

> Before the deploying Revizor, please modify the file <i class="icon-cog"></i> _revizor-config.groovy_ coming with Revizor and change setting you need. This file should be placed in the `${userHome}/.grails/` folder.

Then, just deploy the **revizor.war** file to a container you prefer, for example, Apache Tomcat and you will be able to use in a few moments by address _http://localhost:8080/revizor_.

## 2. First login

After the first fresh installation, Revizor [creates](https://github.com/w32blaster/revizor/blob/master/grails-app/conf/BootStrap.groovy) one user **Admin**.

* **username**: `admin@admin.com`
* **password**: `admin123`

![Revizor sign in form](http://ic.pics.livejournal.com/w32blaster/10219455/98237/98237_original.jpg)

## 3. Add your first repository

If the database is empty, you will be redirected to the view **Add new repository**. Fill all the necessary fields to add your first repository (please, refer to the "[Clone Repository](https://github.com/w32blaster/revizor/wiki/Clone-a-repository)" article for details). Click the "Create" button. Depending on your repository size, this operation could take some time.

![Revizor add new repository](http://ic.pics.livejournal.com/w32blaster/10219455/98492/98492_original.jpg)

## 4. That's done.

That is all. Now you can add new users, browse the repository, create reviews, add new repositories and so on...
