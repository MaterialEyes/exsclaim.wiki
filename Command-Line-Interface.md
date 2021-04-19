## Requirements

- You must also have [[EXSCLAIM installed|Installation]].

## Usage

To use the CLI, open a command line interpreter (bash, zsh, Windows PowerShell, etc). You can use the following commands:
- exsclaim run
- exsclaim view
- exsclaim test
- exsclaim train

### exsclaim run

Use this command to run the exsclaim pipeline. To run, type in:
```
$ exsclaim run /path/to/query.json [-t]
```
Where /path/to/query.json is the path (absolute or relative) to a [[Query JSON|Query-JSON]] file. -t is an optional flag for specify which tools to include in the pipeline. Omitting -t includes all tools ([[JournalScraper|JournalScraper]], [[CaptionDistributor|CaptionDistributor]], and [[FigureSeparator|FigureSeparator]]). Otherwise, include the first letter of each tool you wish to use. This is order and case insensitive. For example, if you want to use the JournalScraper and FigureSeparator:
```
$ exsclaim run query.json -t jf
```
is equivalent to:
```
$ exsclaim run query.json -t Fj
```

### exsclaim view
Use this command to run the [[User Interface|User-Interface]]. Optional flags include:
 - configuration (-c): Path to an INI configuration file, containing username and password for database
 - bind (-b): If included, will make supplied configuration file the new default configuration file
 - initialize (-i): If included, will try to create database and user included in configuration file

For the first time running on an installation of exsclaim, you should use:
```
$ exsclaim view -c /path/to/configuration.ini -bi
```
and for successive runs:
```
$ exsclaim view
```

### exsclaim test

To test exsclaim, try:
```
$ exsclaim test
```
This will run a few simple tests. If the last test fails, your installation may still be correct. This test compares a resulting exsclaim.json against a reference and minor differences (between floats, OS specific paths, or spacy version specific caption predictions) are okay. 


```
$ exsclaim view
```
Then navigate to your preferred web browser and go to http://127.0.0.1:8000/

## Troubleshooting

If you get an error like `django.db.utils.ProgrammingError: permission denied for relation django_migrations` or `psycopg2.OperationalError: fe_sendauth: no password supplied`, your default postgres user probably requires a password. Create a file like [database.ini]() with the correct information. Now try:
```
$ exsclaim view --configuration /path/to/your_configuration.ini
```