This process is designed to make it easier to separate out issues that relate to the underlying data changing (i.e. edits to wikidata) from incorrect id's in the various `index.json` files. These steps will isolate the changes in the data JSON files to those changes which result from the new boundary files and metadata.

**1.** Refresh the data from wikidata on master 
```
(master)$ bundle exec build update
(master)$ git add .
(master)$ git commit -m "Refresh data: Update from wikidata"
```

**2.** Rebuild from the updated data on master
```
(master)$ bundle exec build build | tee build_output.txt
(master)$ git add .
(master)$ git commit -m "Rebuild data: Update from wikidata"
```
(include the updated build_output.txt in this commit) so we can see changed warnings

**3.** Assuming the build went without issue push to master
```
(master)$ git push origin master
```

**4.** Rebase your feature branch on master
```
(feature)$ git checkout feature
(feature)$ git rebase master
```
This will probably require resolving conflicts in index.json files. 

**5.** Refresh the data from wikidata on your branch
```
(feature)$ bundle exec build update
```
There may be no change, but if there is:
```
(feature)$ git add .
(feature)$ git commit -m "Refresh data: [whatever you’re adding in your branch]"
```

**6.** Rebuild from the updated data on your branch
```
(feature)$ bundle exec build build | tee build_output.txt
(feature)$ git add .
(feature)$ git commit -m "Rebuild data: [whatever you’re adding in your branch]"
```
(again, include build_output.txt) 
There should be something to commit, because at a minimum a new area should be pulled through into a JSON file.

**7.** Merge your branch to master and push
```
(master)$ git merge feature
(master)$ git push origin master
```


