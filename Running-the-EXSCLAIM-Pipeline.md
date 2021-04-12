# Using the EXSCLAIM Pipeline
Depending on your use case and experience with Python, you can use EXSCLAIM as a Python import, a [[command-line tool|Command Line Interface]], or (easiest) use its [[user interface|User Interface]].

## Requirements
- To use the exsclaim pipeline, you must have it [[installed|Installation]].
- Using EXSCLAIM requires a user-generated query. These tell the pipeline how to run and what to look for. In a query, you specify which keywords to look for, which journals to look for them in, how many to articles to look at, and how to log and store results. The full query schema is available [in the wiki](https://github.com/MaterialEyes/exsclaim/wiki/JSON-Schema#query-json-) and examples can be found [in the query directory](https://github.com/MaterialEyes/exsclaim/tree/master/query).
- Once you have a query, you can choose what tools to run. The options are [[JournalScraper|JournalScraper]], [[CaptionDistributor|CaptionDistributor]], and [[FigureSeparator|FigureSeparator]]. For most cases you will want to run all three, which is the default behavior. 
## Results
The result of running the exsclaim pipeline is a dataset of images from published journal articles labeled with their captions and other extracted metadata. For more information, see [[Viewing Results|Viewing Results]].

# Methods

## Importing EXSCLAIM

You can import EXSCLAIM to run in Python scripts (or modules):
```
from exsclaim.pipeline import Pipeline
test_pipeline = Pipeline(query)
results = test_pipeline.run()
```
<code>query</code> can either be a Python dictionary or the path to a JSON file. Either must have the parameters(/keys/attributes) defined in the [Query JSON schema](https://github.com/MaterialEyes/exsclaim/wiki/JSON-Schema#query-json-) and examples can be found [in the query directory](https://github.com/MaterialEyes/exsclaim/tree/master/query).

If you wish to run only a subset of tools, you can use the keyword arguments like this:
```
results = test_pipeline.run(figure_separator=True, caption_distributor=True, journal_scraper=True)
```
settting those you wish not to use to False. 

## Command-Line Tool

You can utilize EXSCLAIM from the command line:
```
$ exsclaim /path/to/query.json
```
To specify which tools to run, use the <code>--tools</code> flag. The default is to run all tools. For example:
```
$ exsclaim run /path/to/query.json --tools jc
```
After the <code>--tools</code> flag, provide the first letter of each tool you wish to run. The above command will run the JournalScraper and CaptionDistributor.


## User Interface

To use the UI, you must have PostgreSQL installed. To download, check [the official instructions](https://www.postgresql.org/download/).

Then in the command-line, type:
```
$ exsclaim view
```
Do not close your command line window while using the UI. Navigate to http://127.0.0.1:8000/ to use the UI. From here you can navigate to the query page to submit a query using a simple web form, or to the results page to explore and filter results.
