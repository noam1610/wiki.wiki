## Playing with processes

I want to kill all processes which command contain python.
```shell
ps aux | grep python | grep -v "grep python" | awk '{print $2}' | xargs kill -9
```