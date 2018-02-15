1. `bundle install`
2. `redis-server`
3. `sidekiq`
4. `RAILS_ENV=development rake triplestore_adapter:blazegraph:reset`
5. `RAILS_ENV=test rake triplestore_adapter:blazegraph:reset` (for rspec)
6. `rake hydra:server`
