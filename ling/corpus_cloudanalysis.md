# cloudanalysis

Our corpora are analyzed regularly in the cloud, and can be downloaded.

Navigate to where a corpus is located, and run the `cloudanalysis-download.py` script
from giella-core. The `analysed/` directory will be created and filled with the files
from the last analysis run.

**Note:** the analysed files may (are probably) older than the corresponding source
files in `converted/`.

The output from the script will say which commit the source
material is analysed from.

An example, downloading corpus-sme:

```sh
anders@debian:~$ cd gut/giellalt/corpus-sme
anders@debian:~/gut/giellalt/corpus-sme$ python ~/gut/giellalt/giella-core/scripts/cloudanalysis-download.py
corpus-sme: the analysis of commit 13ae84e6fda3 (2026-11-27, 14299/14299 files analysed)
  downloaded 177.7 MB of 177.7 MB
  → analysed/: 14299 analysed files, and manifest.json
converting the .jsonl files to .xml:
analysed: 14299 files converted
```

The first line of the output shows which commit of the corpus this analysis is from.
Use `git show -p COMMIT` (.e.g `git show -q 13ae84e6fda3`) to see when that commit was
made. Inside the parenthesis is when the analysis was done.

The `analysed/manifest.json` file contains more data about the analysis run, including
versions of the tools, and any errors or warnings that happened while analysing.

The `analysed/` directory also contains the files in `.jsonl` format. They are useful
for more programmatic processing of the files (and are the files actually stored in the
cloud), but are not really human readable as-is. The last two lines of the output is explaining
that the files are also being converted to the `.xml` format (done by
`giella-core/scripts/corpus-analysed-jsonl-to-xml.py`).

Use the command `find analysed/ -name "*.jsonl" -delete` to delete all the `.jsonl` files,
if desired.


## Downloading closed corpora

For downloading our closed corpora, the process is exactly the same: `cd` to the directory,
and run the script from giella-core. The first time, you will be asked to authenticate
with github. This is to verify that you have access to the corpus.


## Administrators of cloudanalysis, and developers

Start here: [giellalt/cloudanalysis](https://github.com/giellalt/cloudanalysis).

