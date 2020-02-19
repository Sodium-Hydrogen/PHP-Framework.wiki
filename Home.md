Documentation on all the functions provided by `/resources/phpScripts/functions.php`

This wiki was automatically generated from _DOCS.md_ by using the following 
[script](create_wiki.sh)
```
#!/bin/bash

docs="../PHP-Framework/DOCS.md"

home="../PHP-Framework.wiki/Home.md"
change="../PHP-Framework.wiki/Change-Log-v0.2-to-v1.0.md"
function="../PHP-Framework.wiki/Current-Functions.md"
sidebar="../PHP-Framework.wiki/_Sidebar.md"

awk '{if (match($0, "# Change Log")) exit; print}' $docs > $home
echo "This wiki was automatically generated from _DOCS.md_ by using the following " >> $home
echo "[script](create_wiki.sh)\n\`\`\`" >> $home
cat $0 >> $home
echo "\`\`\`" >> $home

awk '/## Changed/,/`refresh_session`/' $docs > $change
awk '/# Functions #/ {p=1;next}; p==1 {print} /fjfdklasfdasfd/' $docs > $function
echo "# Functions #\n" > $sidebar
grep \#\#\ \` $docs | sort | sed 's/##\|\ \|`//g' | awk '{print "[" $0 "](Current-Functions#"$0")\n"}' >> $sidebar
```
