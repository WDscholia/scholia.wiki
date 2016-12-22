
## Updates for wmflabs

Login to login.tools.wmflabs.org

```
become scholia
cd www/python/
source venv/bin/activate
cd ~/www/python/scholia
git pull
webservice2 uwsgi-python restart  # Wait and pray
tail -f ~/uwsgi.log  # look at set log
```
