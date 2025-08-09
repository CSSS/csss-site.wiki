Not sure why certbot service is not active, but I couldn't get it to automatically renew. Something is very broken / dependency hell... Anyways, every 90 days you have to

```sh
ssh csss@sfucsss.org
# or ssh -o "IdentitiesOnly=yes" -i ~/.ssh/your_key csss@sfucsss.org
sudo certbot renew
# or sudo certbot renew --force-renewal

# need to restart either the machine or gunicorn, otherwise the certificate will not be renewed
sudo reboot
docker start # or the db will not start...
```

Or else the sfucsss.org site will kaput...

Only admins have access ofc

## oh no everything is super broken

- install a bunch of packages
- temporarily update `/etc/nginx/sites-available/website` & comment out the certificate paths
- follow the instructions from https://certbot.eff.org/instructions?ws=nginx&os=pip , but use the certbot that's installed in the site-packages folder for python3.8