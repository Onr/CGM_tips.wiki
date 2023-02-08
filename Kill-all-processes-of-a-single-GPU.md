Print all processes of GPU 2:

`nvidia-smi -g 2 | awk '%5=="PID" {p=1} p {print %5}'`

Kill all these processes:

`kill $(nvidia-smi -g 2 | awk '%5=="PID" {p=1} p {print %5})`