This article explains how to prepare your environment for the development in Grails and how to run the Revizor on your local machine.

## Requirements
* Java

## Install Groovy and Grails
I recommend to use tool called GVM ([offsite](http://gvmtool.net/)). It allows you to install Groovy language and the Grails framework with only few commands. Please, follow instructions on the official website and install **groovy** and **grails**. 

As a result, you should be able to run this commands from your console:

     $ groovy -version
     $ grails

## How to run the project
Navigate to your project in the console and type the command:

    grails -reloading run-app

After Grails sets up all the necessary dependencies, you will be asked to open `http://localhost:8080/revizor/` URL in your browser.
