1. Find specific messages ending with `\n` and dump them to file without enclosing double quotes and without trailing `\n`:
```
find . -type f | xargs grep -I LogError | grep -oP '(?<=_\(\").*(?=\\n\"\))' | uniq > lines.txt
```

2. Remove lines with ampersands `&`, they are not supported, and will causes errors.

3. Reformat messages to remove wrapping (add `--no-wrap` option inside `po/update.py`)
```
cd build
cmake -GNinja -DCMAKE_BUILD_TYPE=Debug ..
ninja potfiles
cd ../po
python update.py ../build/po/FontForge.pot
```

4. Locate each message in the source code and strip the trailing `\n`:
```
cat lines.txt | xargs -d '\n' -I % find . -type f -name "*.c" -exec sed -i 's/\"%\\n\"/\"%\"/g' {} +
```

5. Locate each message in each of the translation files and strip the trailing `\n` both from it and from its translation. Append `⬤` to the end of `msgstr` to trigger Crowdin update. Crowdin ignores whitespace differences, so when we just strip the newline from `msgstr`, this change is discarded. `⬤` is just a convenient character, which never occurs in the source or in the messages.
```
cat lines.txt | xargs -d '\n' -I % find po -type f -name "*.po" -exec sed -i -e 's/\"%\\n\"/\"%\"/g' -e '/\"%\"/{n;s/\\n\"/⬤\"/;}' {} +
```

6. Run script to find numeric Crowdin ids and update the `msgid` values. This is necessary, since just uploading modified `msgid`s would break the relations and just create a bunch of untranslated strings, with all the existing translations being lost. This script is *very* slow.
```
#!/bin/bash

# Check if a file is provided as an argument
if [ "$#" -ne 1 ]; then
    echo "Usage: $0 <filename>"
    exit 1
fi

# Read the file line by line
while IFS= read -r line; do
    crowdin_id=`java -jar build/4.8.0/crowdin-cli.jar string list -c .crowdin.yml --plain --croql="identifier contains \"$line\""`
    echo $crowdin_id
    java -jar build/4.8.0/crowdin-cli.jar string edit $crowdin_id -c .crowdin.yml --text="$line"
done < "$1"
```

7. Upload modified `.po` files to Crowdin - **Make sure to check "Approve added translations**. This is necessary to override already approved translations, but unfortunately makes all translations approved.

8. Strip all the circles
```
find po -type f -name "*.po" -exec sed -i -e 's/⬤//g' {} +
```

9. Upload modified `.po` files to Crowdin again.