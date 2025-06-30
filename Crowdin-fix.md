Find specific messages ending with `\n` and dump them to file without enclosing double quotes and without trailing `\n`:
```
find . -type f | xargs grep -I LogError | grep -oP '(?<=_\(\").*(?=\\n\"\))' | uniq > lines.txt
```

Locate each message in the source code and strip the trailing `\n`:
```
cat lines.txt | xargs -d '\n' -I % find . -type f -name "*.c" -exec sed -i 's/\"%\\n\"/\"%\"/g' {} +
```

Locate each message in each of the tranlation files and strip the trailing `\n` both from it and from its translation
```
cat lines.txt | xargs -d '\n' -I % find po -type f -name "*.po" -exec sed -i -e 's/\"%\\n\"/\"%\"/g' -e '/\"%\"/{n;s/\\n\"/\"/;}' {} +
```

Find numeric CrowdIn id from message:
```
java -jar crowdin/crowdin-cli.jar string list -c .crowdin.yml --plain --croql='identifier contains "%"'
```