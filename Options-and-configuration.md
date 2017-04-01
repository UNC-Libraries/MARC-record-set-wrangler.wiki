Options are configured in config.yaml. 

This is a [YAML](http://yaml.org/) file. The indentation in YAML is meaningful, so: 
- Edit it in Notepad, Sublime Text, or some other text editor that will not "help" you with the indentation.
- Pay attention to the indentation!
- If you get errors related to your config file, suspect indentation first. A YAML validator can help you find the problem. I like [this one](http://yaml-online-parser.appspot.com/)

More details on: 
- The [configuration levels](https://github.com/UNC-Libraries/MARC-record-set-wrangler/wiki/Configuration-levels) (institution, workflow, collection)
- The [individual options](https://github.com/UNC-Libraries/MARC-record-set-wrangler/wiki/Options), what they do, and how they interact
- Specifying MARC for...
  - [Identifying which fields to include or omit from comparisons](https://github.com/UNC-Libraries/MARC-record-set-wrangler/wiki/Spec-MARC-for-ID)
  - [Writing fields into MARC records](https://github.com/UNC-Libraries/MARC-record-set-wrangler/wiki/Spec-MARC-for-field-add)
- [Combination of options at different configuration levels](https://github.com/UNC-Libraries/MARC-record-set-wrangler/wiki/Combining-options-from-different-configuration-levels)