# Setting up the Library

The **upb.crypto.craco** library, as all the other **upb.crypo** libraries, uses the [Gradle](https://gradle.org/) build tool. In this guide, we show you how to set up a project in your integrated development environment of choice. 

## Cloning the Repo

Naturally, the first thing to do is to clone the repository containing the library you need. 
If you are reading this, you probably know how to do this.

After this is done, we continue by creating a new project in your favorite IDE.
Keep in mind that the library requires at minimum a Java SDK version 8.

## Setting up a project in IntelliJ IDEA

*Note: This was written for IntelliJ IDEA Version 2019.2.4*

Start up IntelliJ IDEA such that the "Welcome to IntelliJ IDEA" appears. In case you already have another project open, clicking **File &rarr; Close Project** will take you to it.

Next, click **Import Project**. 
Now browse to the path where you cloned the library repository. 
The repository contains a **build.gradle** file. 
Select it and click **OK**. Once the import process is done, the project is ready for use.

## Setting up a project in Eclipse

*Note: This was written for Eclipse 2020-03 (4.15.0).*

Open up Eclipse. Select **File &rarr; Import...**. 
As import wizard select **Gradle &rarr; Existing Gradle Project**.
Click **Next** on the introductory information page that pops up.
A window will open up asking you to select the project root directory.
Browse to the location where you cloned the repository to and select the repository folder.
For example, **/home/username/code/upb.crypto.craco**. 
Click **Finish** to finish setup. You can also click **Next** if you want to, for example, select a specific Java SDK.
