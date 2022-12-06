# Bugs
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