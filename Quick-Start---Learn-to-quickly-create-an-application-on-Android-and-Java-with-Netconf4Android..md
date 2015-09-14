#Introduction
This guide shows how to create a simple application using the API.

Our aim is to implement a simple Java application that controls a toaster through a Netconf server that has this capability:

http://netconfcentral.org/ns/toaster
All the features that make the capability to control a toaster is described through the following YANG module:

toaster.yang
http://netconfcentral.org/modulereport/toaster

Our example, we plan to use a YUMA Server that has the ability to make this capability available in a dynamic way through the LOAD Operation.

To learn how to install the server, please consult the appropriate documentation of the project and in particular, for this example, the following guides:

###Yuma Installation Guide:
http://www.yumaworks.com/wp-content/themes/Yuma/images/pdf/yuma-installation-guide.pdf

###Yuma Quickstart Guide:
http://www.yumaworks.com/wp-content/themes/Yuma/images/pdf/yuma-quickstart-guide.pdf

The home directory of the YUMA Tools project is:

http://www.netconfcentral.org
Once you have familiarized yourself with the server you can easily access the next step.

Please note that for our example, for simplicity, the user with which you connect must have superuser privileges on the YUMA Server.

Only a super user can dynamically load a module and initialize it.

A better Android (and no Java) version of our example is Android Netconf Toaster.

This is an Eclipse project that you can safely explore and from which to take ideas for your Android applications.