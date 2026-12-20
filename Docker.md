Run the emulator in a container **on the router itself**. To run it on another machine against OPNsense, see [OPNsense with Docker](OPNsense-with-Docker) instead.

## Docker Compose

```bash
docker compose up -d
```

For automatic adoption on first start, set the `UNIFI_ADOPT_URL` environment variable in `docker-compose.yml`:

```yaml
environment:
  - UNIFI_ADOPT_URL=http://your-controller:8080/inform
```

The container then waits until you click **Adopt** in the controller, checking every 10 seconds.

**Note:** this setup runs the emulator *on the router itself*, so `network_mode: host` is required for the daemon to read the host's real network interfaces. For OPNsense you can instead run it on any Docker host without host networking, see [Deploy with Docker against OPNsense](OPNsense-with-Docker). This only works on **Linux** — Docker Desktop on Windows/macOS does not support host networking.

## Build and run

```bash
docker build -t unifi-gateway .
docker run -d --name unifi-gateway --network host \
  -v $(pwd)/conf:/app/conf \
  unifi-gateway
```
