PMSEncoder is designed to make it easy to configure PS3 Media Server (PMS) web video streaming for a wide variety of sites. This is done by writing short configuration files called **scripts**.

Here's a short example:

```javascript
config {
    profile ('Politiek 24') {
        pattern {
            match { $URI == 'http://livestreams.omroep.nl/nos/politiek24-bb' }
        }

        action {
            // grab the .asx file and extract the first stream into $URI
            scrape '<Ref\\s+href="(?<URI>[^"]+)"\\s*/>'
        }
    }
}
```

Scripts are written in [[Groovy|http://groovy.codehaus.org/]] using a simple [[domain-specific language|http://en.wikipedia.org/wiki/Domain-specific_language]] (DSL) tailored to common web-scraping and transcoder configuration tasks within PMS. The syntax should be easy to pick up for anyone familiar with JavaScript, Java, PHP &c.. In addition, a basic familiarity with [[regular expressions|http://www.regular-expressions.info/quickstart.html]] may be required for some sites.

## Syntax

Scripts use a [[pattern-action|http://en.wikipedia.org/wiki/AWK]] DSL that takes a combination of input arguments and transforms it into a PMS **command**. The keywords within this DSL are methods, many of which take blocks (i.e. closures) as arguments. A number of global variables can be accessed within scripts. Note: keywords and variable names are case-sensitive. Also note that keywords (methods) and the blocks that correspond to them (the blocks passed to those methods) are used interchangeably in the following description e.g. "profile" and "profile block" refer to the same entity (a profile is defined in a profile block).

Each mapping from a set of inputs to a command is defined in a **profile** block, and multiple profiles can be defined within a **config** block. A profile consists of a **pattern** and an **action**. A pattern consists of one or more **match** statements, and an action consists of one or more action statements. If a pattern block matches the input parameters, then the corresponding action block is executed. This can happen multiple times, i.e. multiple different profiles can match a given input. Any changes in the input performed in one matching profile are passed through to subsequent profiles.

The DSL is not limited to the following keywords and their arguments. Arbitrary Groovy statements can appear anywhere inside any of these blocks. These can define and modify local and global variables and perform arbitrary calculations e.g..

```javascript
config {
    def nbcores = $PMS.getConfiguration().getNumberOfCpuCores() // set a local variable
    $DEFAULT_MENCODER_ARGS = [ '-lavcopts', "threads=$nbcores" ] // set a global variable (this particular one is set by default)

    profile('Example Profile') {
        // ...
    }
}
```

### Variables and Methods

Variables are scoped to a block and any blocks it contains. Unless otherwise stated, methods are scoped only to their
enclosing block.

* Config
  * Variables
  * Methods
    * Profile
      * Variables
      * Methods
        * Pattern
          * Variables
          * Methods
        * Action
          * Variables
          * Methods

#### config

A config block is the top-level of a script. It contains one or more profiles.

Example:

```javascript
config {
    profile('Empty Profile') { }
}
```

### Variables

The following variables are available within PMSEncoder scripts. Each variable name is followed by its scope (i.e. the topmost block in which it is defined) in parentheses.

#### $ARGS (Profile)

The list of MEncoder args for this request. By default this is a copy of `$DEFAULT_MENCODER_ARGS`.

#### $DEFAULT_MENCODER_ARGS (Config)

This is a list of the default MEncoder arguments. The current value is defined in the [[builtin `pmsencoder.conf`|http://github.com/chocolateboy/pmsencoder/blob/plugin/src/main/resources/pmsencoder.groovy]] as :

```javascript
    def nbcores = $PMS.getConfiguration().getNumberOfCpuCores()

    // the default MEncoder args - these can be redefined in a custom config file
    $DEFAULT_MENCODER_ARGS = [
        '-prefer-ipv4',
        '-oac', 'lavc',
        '-of', 'lavf',
        '-lavfopts', 'format=dvd',
        '-ovc', 'lavc',
        '-lavcopts', "vcodec=mpeg2video:vbitrate=4096:threads=${nbcores}:acodec=ac3:abitrate=128",
        '-ofps', '25',
        '-cache', '16384', // default cache size; default minimum percentage is 20%
        '-vf', 'harddup'
    ]
```

##### Example 

Globally double the cache size:

```javascript
config {
    $DEFAULT_MENCODER_ARGS -= [ '-cache', '16384' ]
    $DEFAULT_MENCODER_ARGS += [ '-cache', '32768' ]
    // ...
}
```

#### $EXECUTABLE (Profile)

The name/path of the program to be used to execute the command. This defaults to the system's MEncoder path (which can be overridden by the `mencoder_path` option in `PMS.conf`).

This can be modified to use a different transcoder e.g. vlc, youtube-dl or hls-player. If it is modified, it is up to the code in the action to set up `$ARGS` correctly (e.g. using `$OUTPUT` and `$URI`). If not modified, then PMSEncoder  automatically appends `[ $URI, '-o', $OUTPUT ]` to `$ARGS` before running the command.

##### Example

#### $MATCHES

#### $OUTPUT (Profile)

This is the path to the FIFO used by PMS. It should only be necessary to consult this if setting a custom transcoder via `$EXECUTABLE`.

##### Example

#### $PMS (Config)

This is an instance of PMS. See the PMS documentation/source for available methods.

Example:

```javascript
config {
    def nbcores = $PMS.getConfiguration().getNumberOfCpuCores()
    
    profile ('YouTube Extreme HD') {
        pattern {
            match { nbcores > 4 }
        }

        action { ... }
    }
}
```
    
#### $URI (Profile)

The URI of the current web page or video. This is the `videostream` URI from `WEB.conf` or the enclosure URI from the Web feed.

##### Example

```javascript
config {
    profile ('Example') {
        pattern {
            match { $URI == 'http://www.example.com' }
        }

        action { ... }
    }
}
```

#### $YOUTUBE_ACCEPT (Config)

A list of integers corresponding to YouTube formats (full list here).

##### Example