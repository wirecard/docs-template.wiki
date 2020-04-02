# Config

## Example Config

```yaml
# Asciidoctor settings
asciidoc:
  # Specify the index file
  index:
    file: index.adoc
  # Specify the level on which pages will be split up
  # by the multipage converter
  multipage_level: 2

# Build directories
build:
  # Build dir for asciidoctor content
  dir: /tmp/build
  html:
    # HTML dir: output of the asciidoctor build
    dir: /tmp/build/html

# Enable extensions
# List of extension class names which will be loaded
extensions:
  enable:
    - IfChecker
    - IdChecker
    - LinkChecker
    - PatternBlacklist

# Enable processes
# List of process class names which will be loaded
processes:
  pre:
    enable:
      - CombineAndTranspileJS
  post:
    enable:
      - CompileSearchIndex
      - Rename
      - HTMLTest
      - CodeRayStyleCopy

# Settings for individual checkers/extensions
checkers:
  pattern:
    # Specify the blacklist file for the PatternChecker extension
    blacklist: blacklist.txt

# Search index settings
search:
  # DO NOT CHANGE
  index:
    file: lunrindex.json
  # DO NOT CHANGE
  db:
    file: lunrdb.json
  # Exclude the following file from the search index
  exclude:
    - docinfo*.html
    - index.html
    - Imprint.html
    - ContactUs.html

# DEPRECATED
log:
  file: /tmp/log.json

# Table of contents settings
# DO NOT CHANGE
toc:
  json_file: toc.json
  html_file: toc.html
```
