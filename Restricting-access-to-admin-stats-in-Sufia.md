In config/routes.rb, 

`if defined?(Sufia::StatsAdmin)
    namespace :admin do
      constraints Sufia::StatsAdmin do
        get 'stats' => 'stats#index', as: :stats
      end
    end
  end`

uses constraints to restrict Sufia::StatsAdmin

then in config/initializer/stats_admin.rb

`class Sufia::StatsAdmin
  def self.matches?(request)
    current_user = request.env['warden'].user
    return false if current_user.blank?
    current_user.groups.include? 'umg/up.dlt.scholarsphere-admin-viewers'
  end
end`

constraints is defined by matches to request by making sure the user is in certain group