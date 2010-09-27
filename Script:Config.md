A config block is the top-level of a script. It contains one or more profiles.

Example:

```javascript
config {
    profile('Empty Profile') { }
}
```

* **Config**
    * [[Profile|Script:Profile]]
        * [[Pattern|Script:Pattern]]
        * [[Action|Script:Action]]


### Methods

#### profile

Define a profile. See the [[Profile page|Script:Profile]] for more details.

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