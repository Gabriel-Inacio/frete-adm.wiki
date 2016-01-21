ssh frete-adm@frete-adm.kinghost.net
cd apps_rails/frete
RAILS_ENV=production rails c
RAILS_ENV=production rake db:migrate
rake assets:precompile RAILS_ENV=production
touch tmp/restart.txt