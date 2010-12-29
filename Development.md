To build PMSEncoder, you'll need to have [[Maven|http://maven.apache.org/]] 2.x (recommended) or 3.x (untested) installed. On Debian/Ubuntu, this is provided by the `maven2` package.

First of all, download and install the external dependencies (this only needs to be done once):

```sh
    mvn com.savage7.maven.plugins:maven-external-dependency-plugin:resolve-external
    mvn com.savage7.maven.plugins:maven-external-dependency-plugin:install-external
```

Note: the first command may take several minutes.

Then run the default Maven goal to test:

```sh
    mvn
```

If there are errors/failures, take a look at `target/surefire-reports/index.html` and/or the .txt files in `target/surefire-reports`. 

Use the assembly goal to build the PMSEncoder jar in the <code>targets</code> directory:

```sh
    mvn package assembly:single
```