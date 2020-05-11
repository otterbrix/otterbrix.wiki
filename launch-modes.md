### script execution mode Default
```
rocketjoed run.py
```

### script execution mode  and ipyparrlel
```
ipcontroller --debug -f /root/.ipython/profile_default/security/ipcontroller-engine.json
rocketjoed run.py --jupyter_engine --worker_number 2 --jupyter_connection /root/.ipython/profile_default/security/ipcontroller-engine.json
```