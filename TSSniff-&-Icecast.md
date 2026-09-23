A dongle usually have a limited speed of the Wi-Fi capabilities that the hardware have.

So relaying it to icecast could lease the load to the main host instead of the dongle.

`relay.sh`:
```
#!/usr/bin/env bash
CMD=(
  ffmpeg
  -fflags +genpts
  -i http://192.168.100.1:6969/stream
  -map 0    
  -c copy
  -muxpreload 0
  -muxdelay 0
  -f mpegts
  -content_type video/mp2t
  "icecast://tv:tv@127.0.0.1:8000/tv"
)

exec "${CMD[@]}"
```

You will have to adjust the values accordingly to your setup.

Turn it to executable:
```
chmod +x relay.sh
```

Then run it:
```
./relay.sh
```