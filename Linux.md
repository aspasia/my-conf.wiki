- What takes so much space? 
   - ```sudo du -sh``` 
   -  ```df -h```

- System information

    egrep '(processor\|model name|cpu MHz|physical id|siblings|core id|cpu cores)' /proc/cpuinfo
processor

- Split monitors (external monitor)
   
  https://christian.amsuess.com/tools/arandr/
- paste things to internet
    ```cat ~/.ssh/id_rsa.pub | curl -F c=@- https://ptpb.pw```

- check available versions of package pat-get
  https://unix.stackexchange.com/questions/6284/check-package-version-using-apt-get-aptitude

- upstart services
   https://www.jamescoyle.net/cheat-sheets/791-update-rc-d-cheat-sheet

- port listening to localhost or....
  ```netstat -lnt | awk '$6 == "LISTEN" && $4 ~ /\.445$/'```
  java     12075 aspra  158u  IPv6 405184      0t0  TCP *:3000 (LISTEN)
  OR
  java     12481 aspra  158u  IPv6 410017      0t0  TCP localhost:3000 (LISTEN)
