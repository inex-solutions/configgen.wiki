This version of ConfigGen is a re-write of the original [ConfigGen](https://configgen.codeplex.com/).

For the support status of ConfigGen v1 features, please see [Supported v1 features](https://github.com/inex-solutions/configgen/wiki/Supported-v1-features).

##ConfigGen 

Welcome to ConfigGen - primarily a configuration file generator, but also a general templating engine.

##Overview (or "why do I need ConfigGen?")

ConfigGen's main aim is to relieve you from the tyranny of managing configurations files for all your environments and machines. 

Rather than having to manually maintain copies of files for each workstation, server, or environment, ConfigGen reduces the problem to a single template (the core of your configuration file) together with a configuration spreadsheet that contains the individual settings for each machine or environment.

At it simplest, the template file is your existing configuration file where the values that vary between machines are replaced with tokens, and the spreadsheet is a tabulated view of the value of these tokens for each machine. ConfigGen also allows the structure of the configuration file to vary between environments. 

