This wiki was automatically generated from _DOCS.md_ by using the 
[following script](create_wiki.sh)
```
#!/bin/bash

docs="../PHP-Framework/DOCS.md"

home="../PHP-Framework.wiki/Home.md"
theme="../PHP-Framework.wiki/Theme.md"
change="../PHP-Framework.wiki/Change-Log-v0.2-to-v1.0.md"
function="../PHP-Framework.wiki/Current-Functions.md"

sidebar="../PHP-Framework.wiki/_Sidebar.md"
footer="../PHP-Framework.wiki/_Footer.md"


# Page creation
awk '{if (match($0, "# Theme")) exit; print}' $docs > $home
awk '/## page\/index\.php /,/----/' $docs > $theme
awk '/## Changed/,/----/' $docs > $change
awk '/# Functions #/ {p=1;next}; p==1 {print} /fjfdklasfdasfd/' $docs > $function

# Side bar creation
echo "# [Themes](Theme) #" > $sidebar
echo "# [Change Log](Change-Log-v0.2-to-v1.0) #" >> $sidebar
echo "# [Functions](Current-Functions) #\n" >> $sidebar
grep \#\#\ \` $docs | sort | sed 's/##\|\ \|`//g' | awk '{print "[" $0 "](Current-Functions#"$0")\n"}' >> $sidebar

# Footer creation
echo "This wiki was automatically generated from _DOCS.md_ by using the " > $footer
echo "[following script](create_wiki.sh)\n\`\`\`" >> $footer
cat $0 >> $footer
echo "\`\`\`" >> $footer
```
