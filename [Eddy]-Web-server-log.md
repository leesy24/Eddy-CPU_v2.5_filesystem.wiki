```
# tail -f /tmp/thttpd.log
192.168.0.10 - - [26/Nov/2009:23:10:22 +0000] "GET /cgi-bin/setagent.cgi?type=0 HTTP/1.1" 200 25000 "" "Mozilla/5.0 (Windows NT 6.3; Win64; x64; ; NCLIENT50_AAP76F7C876FF2) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36"
```

```
# tail -f /tmp/thttpd.log &
192.168.0.10 - - [26/Nov/2009:23:10:22 +0000] "GET /cgi-bin/setagent.cgi?type=0 HTTP/1.1" 200 25000 "" "Mozilla/5.0 (Windows NT 6.3; Win64; x64; ; NCLIENT50_AAP76F7C876FF2) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36"
```