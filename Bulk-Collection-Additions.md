Occasionally, there is a need to add many existing works to a collection in ScholarsArchive. The following code can be used to perform this using the Rails console. 

- **ids** : An array of the work IDs to be associated with a collection
- **collection_id** : The ID of the collection to add works to

**ActiveFedora Query Limit** : `ActiveFedora::Base.find` is a heavy query and should probably be limited to an array of 1000 or fewer work IDs.

```
all_ids = [1,2,3,4]
collection_id = 'abc'

the_collection = Collection.find(collection_id)
the_collection.reindex_extent = Hyrax::Adapters::NestingIndexAdapter::LIMITED_REINDEX

all_ids.each_slice(1000) do |ids|
  works = ActiveFedora::Base.find(ids)
  works.each do |w|
    w.member_of_collections << the_collection
    w.save
  end
end
```

