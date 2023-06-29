### Too many open files
There is a setting in the server that limits the number of simultaneous open files for all the users and for each individual user. If That limit is too low, it can be increased.
The error will look like:
```
RuntimeError: received 0 items of ancdata
```
To check the current user limit:
```
ulimit -n 
```
To change the user limit to 4096
```
ulimit -n 4096
```

### Slow run time / too much ram is used ###
You should limit the number of CPUs to a relatively small number, setting it too high or not setting it at all can results in significate slower runtime.

### Docker problem after restarting
If an error occurs: Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock:
run:
```
sudo chmod 666 /var/run/docker.sock
```