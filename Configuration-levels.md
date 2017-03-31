# Vocabulary used 
- "Your config" or "config file" refers to your customized config.yaml file, containing all your settings
- "Configs" - used to refer to a set of options. Along with your institution config, you may have 3 workflow configs and 7 collection configs set up in your config file. 
- "Options" - the individual settings/decisions you make within each config. A given option can appear in multiple configs, and have a different value in each.

# The three levels
You can set options at three levels in your config: 
- Institution
- Workflow
- Collection

# Why the different levels? 
The intent was to allow this tool to be as flexible as possible, and to be able to use it to do different things without having to completely reset all your options every time. 

The basic idea behind the configuration levels is: 
- There are some options that are probably going to always be the same at your library. Examples include whether you can overlay records on a "merged record" point (019$a or 035$z), or what MARC fields qualify for being put under authority control in your system. These are your **institution** configs. 
- There are some general kinds of workflows that apply to multiple collections. You may need to split incoming MARC into separate files based on whether the records are going to overlay existing records in your system. The options to make this happen make sense as **workflow** options, since this might be useful for lots of collections.
- We often have collection-specific requirements. Examples include: adding a field with the collection name, or a collection-specific prefix or suffix added to the record ID(s). Configure these as **collection** options. 

When you run the script: 
- Your institution options are always used
- All your workflow configs are listed and you pick which one you want to use
- All your collection configs are listed and you pick which one to use

# Lots of flexibility, but take care... 
If you wanted to put all your options in your collection configs, you could do that. 

If you wanted to specify all your options in your institution config and just use this tool for one specific thing, you could. 

You can sort of do whatever you like. 

When the script runs, you tell it what workflow and what collection configs to use. It combines these with your institution config and does what you've specified. 

# But how are the configs combined when the script runs? 
We start with the options in your institution config. 

    ---
    institution: 
      main id: '001'
      merge id: '019'
      cat lang:
        - 'eng'
      warning flag spec:
        - tag: '999'
          i1: '6'
          i2: '6'
          subfields:
            - delimiter: 'a'
              value: 'WARNING'
            - delimter: 'b'
              value: '[WARNINGTEXT]'
      elvl AC map:
        '2': 'noAC'
        '3': 'noAC'
        '4': 'noAC'
        '5': 'noAC'
        '7': 'noAC'
        '8': 'noAC'
        'K': 'noAC'
        'L': 'noAC'
        'M': 'noAC'
        'J': 'noAC'
        ' ': 'AC'
        '1': 'AC'
        'I': 'AC'
      use id affix: false

There are several different patterns of how these options are specified. How options at different config levels interact with each other depends on which pattern that option follows. 

## Option pattern: simple booleans
An example of a simple boolean pattern in the institution config above is: 

      use id affix: false

The same boolean option, set in a more specific config, will override higher level config. The following specifies that we do want to use id affix for this particular workflow: 

    workflows:
      My first workflow:
        use id affix: true

A boolean option set in a workflow config will override the same option set in the institution config. 

A boolean option in a collection config will override the same option set in the institution config or the workflow config it is being used with. 

## Option pattern: Lists
Lists start after a colon(:) and each item in a list is on a new line starting with a hyphen(-). 

In the institution config above, 'cat lang' and 'warning flag spec' are both lists. Each of them is a list of one item. ('Subfields', underneath 'warning flag spec' is a list of two items).

When a list option is specified at multiple levels, the list items from the more specific config is added to the list from the broader config. 

For example, we could say the following in addition to our institution spec above: 

    workflows:
      My first workflow:
        use id affix: true
      cat lang:
        - 'fre'
    collections:
      German cataloging collection:
      cat lang:
        - 'ger'

If we tell the script to use the "My first workflow" config and the "German cataloging collection" config, internally it will produce the following instructions for itself: 
      cat lang:
        - 'eng'
        - 'fre'
        - 'ger'

List options are deduplicated after they are combined, so if for some reason we had specified a cat lang of 'eng' in our institution, workflow, and collection configs, the script will only check for English, and it will only do it once. Internally, it will have: 

      cat lang:
        - 'eng'
