### Create a Google Project for SA@OSU
1. Login https://console.developers.google.com/project with your ONID, then select 'oregonstate.edu' in the Organization drop-down
2. A project we created for SA@OSU is with project_id "scholarsarchive-165716"
3. Add Google Analytics API to SA@OSU through API Manager: https://console.developers.google.com/apis/dashboard?project=scholarsarchive-165716
4. Create service account for SA@OSU: https://console.developers.google.com/iam-admin/serviceaccounts/project?project=scholarsarchive-165716, select p12 as format and take the a client email address (e.g., scholarsarchiveanalytics@scholarsarchive-165716.iam.gserviceaccount.com), a private key file, and a private key secret/password provided by Google
### Edit analytics.yml
Edit config/analytics.yml on the shared dir with the following information
* The path to the private key
* The password/secret for the privatekey
* The Service Account ID (email)
* An application name (you can make this up)
* An application version (you can make this up)
### Pre-load Legato
Add legato.rb to config/initializer on shared dir
Rails.application.config.after_initialize do
  # If Google Analytics are enabled, pre-load the models which rely on
  # Legato::Model.extended(base) dynamic profile method generation. Non-production
  # environments wouldn't necessarily have this eager loaded by default.
  if Hyrax.config.analytics
     require 'legato'
     require 'hyrax/pageview'
     require 'hyrax/download'
  end
end
### Create a new Google Analytics property for tracking with SA@OSU
1. Login to https://analytics.google.com and you need privilege to create a new property under the OSU Libraries account (contact Ryan Ordway), the property id for SA@OSU Hyrax is UA-35760875-19
2. Grant the client email of SA@OSU write and access permission to the new property: go to the Admin tab for your Google Analytics account. Click on User Management, in the Account column, and add "Read & Analyze" permissions for the OAuth client email address.
### Enable Google Analytics tracking
Set config.google_analytics_id with the new property id, config.analytics = true and config.analytic_start_date in config/initializers/hyrax.rb on shared dir
### Sym-link analytics.yml
Finally, do not forget to symlink the analytics.yml under current dir to the one in the shared dir (the one with all the correct settings) on server.
ln -s /data0/hydra/shared/config/analytics.yml analytics.yml