# Doorbell snapshot for Control4 (go2rtc)

Serves a JPEG snapshot of a UniFi Protect doorbell, so a Control4 touchscreen (or anything
that can load an image URL) can show it:

```
http://<server-ip>:1984/api/frame.jpeg?src=doorbell
```

No login. Each request grabs a fresh frame from the doorbell (about 0.4 to 0.9 s), so the
refresh rate is however often the client reloads the URL.

## How it runs

- Docker (tested on Docker Desktop for Windows, Linux containers) as the `go2rtc-doorbell`
  container (`alexxit/go2rtc`, which includes ffmpeg), with `restart: unless-stopped`.
- With `HOST_IP` set in `.env`, the API is published only on that address, so
  `127.0.0.1:1984` won't answer.

## Setup

1. In Protect, open the doorbell's settings and enable the **Medium Resolution** RTSPS stream.
2. Copy `go2rtc.example.yaml` to `go2rtc.yaml` and put in the Protect address and token,
   converted to plain RTSP as shown in the example. `go2rtc.yaml` is git-ignored because the
   token gives access to the camera.
3. Copy `.env.example` to `.env` and set `HOST_IP` to the Docker host's address, or leave it
   unset to listen on all addresses.
4. Start it:

   ```powershell
   docker compose up -d
   ```

5. On Windows, allow the API port through the firewall from an admin PowerShell. Include
   whichever profile the network uses (Domain if the server is domain-joined).

   ```powershell
   New-NetFirewallRule -DisplayName "go2rtc API" -Direction Inbound -Protocol TCP -LocalPort 1984 -Action Allow -Profile Domain,Private
   ```

6. Check it:

   ```powershell
   Invoke-WebRequest 'http://<server-ip>:1984/api/frame.jpeg?src=doorbell' -OutFile test.jpg
   ```

After changing `go2rtc.yaml`, restart the container: `docker restart go2rtc-doorbell`.
