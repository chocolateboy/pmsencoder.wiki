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
            scrape '<Ref\\s+href="(?<$URI>[^"]+)"\\s*/>'
        }
    }
}
```

Scripts are written in [[Groovy|http://groovy.codehaus.org/]] using a simple [[domain-specific language|http://en.wikipedia.org/wiki/Domain-specific_language]] (DSL) tailored to common web-scraping and transcoder configuration tasks within PMS. The syntax should be easy to pick up for anyone familiar with JavaScript, Java, PHP &c.. In addition, a basic familiarity with [[regular expressions|http://www.regular-expressions.info/quickstart.html]] may be required for some sites.

## Locations

There are three ways to add scripts. For simple cases, multiple profiles (see below) can be added to a single script in the PMS directory. For a more modular setup, scripts can be dropped into a script directory. This can either be in a default location or in an alternative location specified in a script.

### Default script

The default location for a custom PMSEncoder script is the PMS directory. If a file called `pmsencoder.conf` or `pmsencoder.groovy` is found in this location, then it is loaded when the PMSEncoder plugin is initialized.

### Default script directory

Alternatively, one or more scripts can be placed in the default PMSEncoder script directory. This can either be:

1. a `pmsencoder` subdirectory of the PMS directory e.g. `/path/to/PMS/pmsencoder/`
2. a `pmsencoder` subdirectory of the PMS plugins directory e.g. `/path/to/PMS/plugins/pmsencoder/`

As with the default script, these scripts can a `.conf` or `.groovy` extension e.g. `site.conf`, `another-site.groovy`.

### Custom script directory

Alternatively, a script directory path can be specified in a script e.g. in the default script. This is done by means of the $SCRIPT_DIRECTORY variable (see below).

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

### Keywords

#### config

A config block is the top-level of a script. It contains one or more profiles.

Example:

```javascript
config {
    profile('Empty Profile') { }
}
```