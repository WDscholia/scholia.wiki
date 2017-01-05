
## Updates for wmflabs

Login to login.tools.wmflabs.org

```
become scholia
source ~/www/python/venv/bin/activate
cd ~/www/python/scholia ; git pull
webservice2 uwsgi-python restart  # Wait and pray
tail -f ~/uwsgi.log  # look at web log
```
