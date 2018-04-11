This process is designed to make it easier to separate out issues that relate to the underlying data changing (i.e. edits to wikidata) from incorrect id's in the various `index.json` files. These steps will isolate the changes in the data JSON files to those changes which result from the new boundary files and metadata.

1. Refresh the data from wikidata on master 
   * `bundle exec build update`
   * `commit -m “Refresh data: Update from wikidata”`
2. 