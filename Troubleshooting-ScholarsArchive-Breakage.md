### Intro

Ack! Looks like something is wrong with ScholarsArchive@OSU! What do we do?

- Keep calm. 

There are a few issues that can arise in SA@OSU and hopefully the solution is much more simple than thought.

- First off, what is the issue?

Is it failing on ingest? Is it not responding? or is it something else? 

### Failing ingest

If SA@OSU is failing ingest, check the logs. `tail -f production.log` is a good way to follow a log as you are trying to see what happens.

Next try and ingest a work. You'll most likely be met with an Ack! message and this is fine. Follow the logs and look for any 500 errors that are occurring. 

If you see a LDP::Conflict, that is a good sign.
  - Fire up the rails console 
  - Run `[::Noid::Rails::Service.new.minter.mint, ::Noid::Rails::Service.new.minter.mint]` 
  - Try and ingest a work again.

Last resort if nothing else is working 
- Kill sidekiq and puma and either let monit.d restart them or to restart them in the shared/app.sh or shared/sidekiq.sh scripts

### Other troubleshooting ideas 
* For Web Server-based errors:  Parse the puma.log for errors  Parse puma.err.log 
* For App-based Errors:  parse production.log 

