This process is designed to make it easier to separate out issues that relate to the underlying data changing (i.e. edits to wikidata) from incorrect id's in the various `index.json` files. These steps will isolate the changes in the data JSON files to those changes which result from the new boundary files and metadata.

1. Refresh the data from wikidata on master 
   * `$ bundle exec build update`
   * `$ git add .`
   * `$ git commit -m “Refresh data: Update from wikidata”`
2. Rebuild from the updated data on master
   * `$ bundle exec build build | tee build_output.txt`
   * `$ git add .`
   * `$ commit -m “Rebuild data: Update from wikidata”`
3. Assuming the build went without issue push to master
   * `$ git push origin master`