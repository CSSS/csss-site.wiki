Not sure why certbot service is not active, but I couldn't get it to automatically renew. Something is very broken / dependency hell... Anyways, every 90 days you have to

```sh
ssh csss@sfucsss.org
# or ssh -o "IdentitiesOnly=yes" -i ~/.ssh/your_key csss@sfucsss.org
sudo certbot renew

# need to restart either the machine or gunicorn, otherwise the certificate will not be renewed
sudo reboot
docker start # or the db will not start...
```

Or else the sfucsss.org site will kaput...

Only admins have access ofc