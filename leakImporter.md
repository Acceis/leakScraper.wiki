### What is leakImporter
LeakImporter is the tool dedicated to import leaks into your mysql database. It takes a standardized leak file in input.
*screenshot to come*

### Using leakImporter
`python3 leakImporter.py <leakName> <leakFile>`

Eg: `python3 leakImporter.py Tumblr tumblr.txt`

#### Side note
You will need enough disk space to store your leak file twice. Leak Importer creates a copy of the file in your /tmp (not for fun ofc, for processing purposes).