To build PMSEncoder (e.g. to apply/test fixes), you'll need to install the PMS and "RegExPlus":http://codesaway.info/RegExPlus/ jars in your local Maven repo:

```sh
    mvn install:install-file -DgroupId=com.google.code.ps3mediaserver \
        -DartifactId=ps3-media-server \
        -Dversion=1.20.409 -Dpackaging=jar -Dfile=/path/to/pms.jar

    mvn install:install-file -DgroupId=info.codesaway.util.regexplus \
        -DartifactId=regex-plus \
        -Dversion=2010-05-05 -Dpackaging=jar -Dfile=/path/to/RegExPlus.jar
```

Then run the default Maven goal to test:

```sh
    mvn
```

And the assembly goal to build the PMSEncoder jar in the <code>targets</code> directory:

```sh
    mvn assembly:assembly
```