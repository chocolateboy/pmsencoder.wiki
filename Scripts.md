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

Scripts are written in [[Groovy|http://groovy.codehaus.org/]] using a [[domain-specific language|http://en.wikipedia.org/wiki/Domain-specific_language]] tailored to common web-scraping and transcoder configuration tasks within PMS. The syntax should be easy to pick up for anyone familiar with JavaScript, Java, PHP &c.. In addition, a basic familiarity with [[regular expressions|http://www.regular-expressions.info/quickstart.html]] may be required for some sites.

## Locations

There are three ways to add scripts. For simple cases, multiple profiles (see below) can be added to a single script in the PMS directory. For a more modular setup, scripts can be dropped into a script directory. This can either be in a default location or in an alternative location specified in a script.

### Default script

The default location for a custom PMSEncoder script is the PMS directory. If a file called `pmsencoder.conf` or `pmsencoder.groovy` is found in this location, then it is loaded when the PMSEncoder plugin is initialized.

### Default script directory

Alternatively, one or more scripts can be placed in the default PMSEncoder script directory. This can either be:

1. a `pmsencoder` subdirectory of the PMS directory e.g. /path/to/PMS/pmsencoder/
2. a `pmsencoder` subdirectory of the PMS plugins directory e.g. /path/to/PMS/plugins/pmsencoder/

As with the default script, these scripts can a `.conf` or `.groovy` extension e.g. `site.conf`, `another-site.groovy`.

### Custom script directory

Alternatively, a script directory path can be specified in a script e.g. in the default script. This is done by means of the $SCRIPT_DIRECTORY variable (see below).

## Syntax

