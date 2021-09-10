# Scripts used for Lab:

## Script 1: Basic Ping Sweep:
```
#!/bin/bash 
for ip in $(seq 2 50); do
        ADDRESS="10.0.5.$ip"
        ping -c 1 "$ADDRESS" ; RESULT=$?
        if [ $RESULT == 0 ]; then
            echo "$ADDRESS" >> sweep.txt
        fi

done 

```