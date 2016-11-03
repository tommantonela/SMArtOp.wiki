This page covers the following topics:

* [Environment](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#environment)
* [Getting the Sources](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#getting-the-Sources)
* [Dependencies](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#dependencies)
* [Using SMArtOP in your Java Code](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#using-smartop-in-your-java-code)
* ["Hello Matrices!"](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#hello-matrices)

## Environment

To use SMArtOp, you need Java 1.7 or superior, which can be downloaded from [here](http://www.oracle.com/technetwork/java/javase/downloads/jre7-downloads-1880261.html). If you have 64-bit operating system, then you should download and install the 64-bit version of Java.

The software is also distributed as a Eclipse proyect. The project was developed in Eclipse Kepler. Nonetheless, any Eclipse version can be used. The latest Neon Eclipse can be downloaded from [here](http://www.eclipse.org/downloads/packages/). Note that if you have a 64-bits system, then you should download and install the 64-bit version of Eclipse.

[Top](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started)

## Getting the Sources

Source code is hosted on Github.
You can download this project in either [zip](https://github.com/tommantonela/SMArtOp/zipball/master) or [tar](https://github.com/tommantonela/SMArtOp/tarball/master) formats.

Also, you can download the [jar](https://github.com/tommantonela/SMArtOp/blob/master/smartop.jar) file of the proyect, which includes all dependencies.

Finally, you can clone the project with Git by running:

`$ git clone https://github.com/tommantonela/SMArtOp.git`

[Top](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started)

## Dependencies

SMArtOp depends of two libraries:

* The [Trove library](http://trove.starlight-systems.com/) is licensed under the Lesser GNU Public License.
* The [JPPF library](http://www.jppf.org/) is licensed under the Apache License V2.0.

[Top](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started)

## Using SMArtOP in your Java Code

1. Make sure you’ve downloaded [SMArtOp](https://github.com/tommantonela/SMArtOp).
2. Create a new project in Eclipse. Find Java Build Path -> Libraries either during project creation or afterwards under “Package Explorer” -> RClick project -> Properties.
3. “Add External Jars…” and select the downloaded smartop.jar.

Other alternative is downloading the project by means of the [.zip](https://github.com/tommantonela/SMArtOp/zipball/master) or [.tar](https://github.com/tommantonela/SMArtOp/tarball/master) file. In those cases, the downloaded file comprises a full Eclipse project. To import such project:

1. Go to File -> Import.
2. From the dialog, select "Existing Projects into Workspace".
3. Click the radio button next to Select archive file and click the Browse button on the following dialog.
4. Find the SMArtOp zip file and click "Open" to select it. If you have selected a file containing an entire Eclipse project, the project name will appear in the box below, already checked.
5. Click "Finish" to perform the import.

[Top](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started)

## "Hello Matrices!"

Once everything is set up, it's time to start coding!



You have now coded your first _SMArtOp_ application! You can continue coding by checking the supported [Matrices](https://github.com/tommantonela/SMArtOp/wiki/Matrices) and [Matrix Operations](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations), or even checking out a [feature selection application](https://github.com/tommantonela/SMArtOp/wiki/Advanced-Application) which leveraged on _SMArtOp_!

[Top](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started)