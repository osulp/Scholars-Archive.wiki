To handle name changes or updates by other organizations (where the URI stays the same) we need to update the fetched label and reindex relevant items. Since our Blazegraph triplestore caches the originally fetched graph, we need to clear out the cached data and re-fetch. The edit forms rely on the local authority YML files for the labels used, so those need to be updated separately.

Recent real example, in Other Affiliation field: `http://www.wikidata.org/entity/Q7060130`
* Old Name: Northwest National Marine Renewable Energy Center
* New Name: Pacific Marine Energy Center

To update a single work, start a Rails Console on the Production Server. 

Then initialize the triplestore:
```ruby
@triplestore ||= TriplestoreAdapter::Triplestore.new(TriplestoreAdapter::Client.new(ENV['SCHOLARSARCHIVE_TRIPLESTORE_ADAPTER_TYPE'] || 'blazegraph',
                                                                                    ENV['SCHOLARSARCHIVE_TRIPLESTORE_ADAPTER_URL'] || 'http://localhost:9999/blazegraph/namespace/development/sparql'))
```
Delete cached graph of URI provided, to clear Blazegraph:
```ruby
@triplestore.delete('http://www.wikidata.org/entity/Q7060130')
```
Create working objects:
```ruby
tps = ScholarsArchive::TriplePoweredService.new
work = ActiveFedora::Base.find(pid)
```
Fetch all labels on URI, should force new remote fetch since Blazegraph is empty:
```ruby
tps.fetch_all_labels(work.other_affiliation)
```
Update index of item:
```ruby
work.update_index
```
The new label should now appear on the work show page. Can also check from the console with:
```ruby
tps.fetch_top_label(work.other_affiliation)
```

**If multiple works need to be updated**, find the relevant works with a Solr query and check number of results:
```ruby
solr_query_str = "other_affiliation_label_ssim:\"Northwest National Marine Renewable Energy Center$http://www.wikidata.org/entity/Q7060130\""

response = ActiveFedora::SolrService.get(solr_query_str, 'fl' => 'id,title_tesim,other_affiliation_label_ssim', 'rows' => 100000, 'sort' => 'id asc')
response.count
```
Then loop through the results and update the index of each one:
```ruby
response['response']['docs'].map{|x| x["id"]}.each do |pid|
  work = ActiveFedora::Base.find(pid)
  work.update_index
end
```


### Relevant Source Code
* https://github.com/osulp/Scholars-Archive/blob/master/app/services/scholars_archive/triple_powered_service.rb
* https://github.com/osulp/triplestore-adapter/blob/master/lib/triplestore_adapter/triplestore.rb