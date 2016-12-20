There are multiple alternatives to integrate _SMArtOp_ in your Java application.

### 1. Building From Source with Maven

The project can be downloaded by means of the [.zip](https://github.com/tommantonela/SMArtOp/zipball/master) or [.tar](https://github.com/tommantonela/SMArtOp/tarball/master) file. In those cases, the downloaded file comprises a the sources and a POM file. In case you do not have Maven, [downloading](http://maven.apache.org/download.cgi) and [installing](http://maven.apache.org/install.html) instructions can be found on the [Maven webpage](http://maven.apache.org/).

The project has to be build with goal: package, which creates both a jar and an uber-jar in the project folder.

The project can be build from the command line by executing in the folder containing the POM file.

```
$ mvn package
```

Alternatively, the project can be imported as a Maven project in your IDE of preference.

Example in Eclipse.

1. Go to File -> Import.
2. From the dialog, select "Existing Maven Projects into Workspace".
3. Click the radio button next to Select archive file and click the Browse button on the following dialog.
4. Find the _SMArtOp_ zip file and click "Open" to select it.
5. Click "Finish" to perform the import.
6. To build. RClick -> Run As -> Maven Build -> goal: package.

The latest Neon Eclipse can be downloaded from [here](http://www.eclipse.org/downloads/packages/). Note that if you have a 64-bits system, then you should download and install the 64-bit version of Eclipse.

### 2. Adding the Jar to a new Eclipse project

1. Make sure you’ve downloaded [_SMArtOp_](https://github.com/tommantonela/SMArtOp/releases/latest).
2. Create a new project in Eclipse. Find Java Build Path -> Libraries either during project creation or afterwards under “Package Explorer” -> RClick project -> Properties.
3. “Add External Jars…” and select the downloaded SMArtOp.jar.

[Top](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started)

For creating your first coding example, check the page ["Hello Matrices!"](https://github.com/tommantonela/SMArtOp/wiki/"Hello-Matrices!").
