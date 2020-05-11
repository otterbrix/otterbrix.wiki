### Script execution mode Default
```Bash
rocketjoed run.py
```

### Script execution mode  and ipyparrlel

```Bash
ipcontroller 
rocketjoed run.py --jupyter_engine --worker_number 2 --jupyter_connection $HOME/.ipython/profile_default/security/ipcontroller-engine.json
```