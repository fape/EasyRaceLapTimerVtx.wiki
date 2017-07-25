[Original setup guide for rpi](https://github.com/polyvision/EasyRaceLapTimer/blob/master/docs/setup_guide.md)

```bash
sudo apt-get install ruby2.3-dev libssl-dev apache2 apache2-dev libapr1-dev redis-server libaprutil1-dev imagemagick libsqlite3-dev bridge-utils wkhtmltopdf hostapd dnsmasq ruby-bundler mosquitto mosquitto-clients libcurl4-gnutls-dev passenger libapache2-mod-passenger
git clone https://github.com/polyvision/EasyRaceLapTimer.git
cd ~/EasyRaceLapTimer/web/
bundle
sudo gem install rake
RAILS_ENV=production rake db:create db:migrate db:seed assets:precompile
sudo cp config_files/000-default.conf /etc/apache2/sites-available/
```
Edit `file /etc/apache2/sites-available/000-default.conf` change paths, user and ip

`sudo service apache2 restart`

Default credentials:

    user: admin@easyracelaptimer.com
    password: defaultpw


Note: for passanger-status see [this](https://www.pistolfly.com/weblog/en/2016/01/passenger-config-and-passenger-status-result-in-an-error-on-centos7.html)
