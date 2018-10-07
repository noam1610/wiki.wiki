## Playing with processes

#### I want to kill all processes which command contain python.
```shell
ps aux | grep python | grep -v "grep python" | awk '{print $2}' | xargs kill -9
```
##### explanation
1. *ps aux* shows all processes
2. *grep python* to filter the python ones
3. *grep -v "grep python"* to remove the previous command itself
4. *awk '{print $2}'* to take only the pid
