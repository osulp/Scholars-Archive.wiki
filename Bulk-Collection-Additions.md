Occasionally, there is a need to add many existing works to a collection in ScholarsArchive. The following code can be used to perform this using the Rails console. 

- **ids** : An array of the work IDs to be associated with a collection
- **collection_id** : The ID of the collection to add works to

**ActiveFedora Query Limit** : `ActiveFedora::Base.find` is a heavy query and should probably be limited to an array of 1000 or fewer work IDs.

```
all_ids = [1,2,3,4]
collection_id = 'abc'

datetime_today = Time.now.strftime('%Y%m%d%H%M%S')
logger = ActiveSupport::Logger.new("#{Rails.root}/log/bulk-collection-additions-#{datetime_today}.log")
logger.info 'Processing bulk collection additions'

the_collection = Collection.find(collection_id)
the_collection.reindex_extent = Hyrax::Adapters::NestingIndexAdapter::LIMITED_REINDEX
logger.info "Adding works to collection #{collection_id}"

all_ids.each_slice(1000) do |ids|
  logger.info "Adding batch of work ids: #{ids.join(',')}"
  works = ActiveFedora::Base.find(ids)
  works.each do |w|
    if w.member_of_collections.detect { |c| c.id == collection_id }.present?
      logger.info "Skipping Work #{w.id}. Work is already in collection #{collection_id}"
      next
    end

    w.member_of_collections << the_collection
    w.save
    logger.info "Added work #{w.id}"
  end
end
```

### Running it in the background
Set the process in the background, and set the shell to not send a HUP command to prevent the process from dying from an unnaturally short timespan. 

```
<ctrl>-<z>
bg
disown -a
``` 
