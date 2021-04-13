## Requirements

- To use the UI, you must have PostgreSQL installed. To download, check [the official instructions](https://www.postgresql.org/download/).
- You must also have [[EXSCLAIM installed|Installation]].

## Usage

To use the UI, open a command line interpreter (bash, zsh, Windows PowerShell, etc) and issue the following command:
```
$ exsclaim view
```
Then navigate to your preferred web browser and go to http://127.0.0.1:8000/

## Troubleshooting

If you get an error like `django.db.utils.ProgrammingError: permission denied for relation django_migrations` or `psycopg2.OperationalError: fe_sendauth: no password supplied`, your default postgres user probably requires a password. Create a file like [database.ini]() with the correct information. Now try:
```
$ exsclaim view --configuration /path/to/your_configuration.ini
```