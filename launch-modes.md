### script execution mode Default
```
rocketjoed run.py
```

### script execution mode  and ipyparrlel

User - user-specific variable
```
ipcontroller --debug -f /User/.ipython/profile_default/security/ipcontroller-engine.json
rocketjoed run.py --jupyter_engine --worker_number 2 --jupyter_connection /User/.ipython/profile_default/security/ipcontroller-engine.json
```