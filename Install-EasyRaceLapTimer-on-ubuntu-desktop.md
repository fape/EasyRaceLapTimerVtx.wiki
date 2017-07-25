```
sudo apt-get install ruby2.3-dev libssl-dev apache2 libapr1-dev redis-server libaprutil1-dev imagemagick libsqlite3-dev bridge-utils wkhtmltopdf hostapd dnsmasq ruby-bundler ruby-bundler ruby-passenger mosquitto mosquitto-clients`
git clone https://github.com/polyvision/EasyRaceLapTimer.git
cd ~/EasyRaceLapTimer/web/
bundle
sudo gem install rake
sudo gem install passenger --no-rdoc --no-ri
RAILS_ENV=production rake db:create db:migrate db:seed assets:precompile
```

