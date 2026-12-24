# Live homelab traffic panel

An animated picture of traffic moving through a homelab: two Proxmox hosts and their VMs on the left, the network in the
middle, a PC on the right. One HTML file, no libraries, no server code. Built with Claude Code.

## How it works

1. **node_exporter** runs on every machine and reports its traffic, CPU and memory.
2. **Prometheus** collects those numbers.
3. **flow.html** runs in your browser. Every 15 seconds it asks Prometheus for the numbers (`/api/v1/query`) and redraws
   the picture as SVG with plain JavaScript.
4. **The animation is CSS.** Each line is dashed, and a keyframe slides the dashes along it:

   ```css
   @keyframes flow { to { stroke-dashoffset: calc(-16px - 2 * var(--gap, 6px)); } }
   .fl { stroke-dasharray: 8px var(--gap, 6px); animation: flow var(--dur, 1s) linear infinite; }
   ```

   JavaScript sets the thickness, the gap and `--dur` (the speed) from the real traffic, on a log scale. More traffic means a
   thicker line and faster dashes.

The main query, bytes per second into each machine:

```
sum by (instance)(rate(node_network_receive_bytes_total{device!~"lo|docker.*|veth.*|..."}[1m]))
```

## Try it first

Download `flow.html` and open it in a browser. It starts with made-up demo data, so you don't need Prometheus yet.

## Set it up

You need Prometheus, plus node_exporter on each machine.

1. Edit the `SETTINGS` block in `flow.html`: your Prometheus address, the two Proxmox hosts, which VMs live on host 2,
   and your PC. Then change `const DEMO = true` to `false`.
2. For friendly names, give each target a `hostname` label in `prometheus.yml`. Without it you see IP addresses.

   ```yaml
   - job_name: node
     static_configs:
       - targets: ['192.168.1.31:9100']
         labels:
           hostname: media-vm
   ```

3. Open `flow.html` in your browser. If it says "Can't reach Prometheus", check the `PROM` address in the settings.

### Show it in Homepage (gethomepage.dev)

1. Put `flow.html` in a folder and mount that folder in Homepage's compose file, then recreate the container:

   ```yaml
   volumes:
     - ./data:/app/public/data:ro
   ```

2. Add an iframe widget in `services.yaml`:

   ```yaml
   - Lab Flow:
       - Live traffic:
           widget:
             type: iframe
             name: labflow
             src: /data/flow.html
             classes: h-96
             allowScrolling: "no"
   ```

3. For the tiles around it, see `services.example.yaml` (servers, speed test, container updates, Prometheus, Proxmox)
   and `settings.example.yaml` (theme and columns).

## Good to know

- Your **browser** talks to Prometheus directly, so it must be able to reach that address.
- If Homepage is on `https://`, browsers block an `http://` Prometheus. Use `https://` for both.
- The layout expects two Proxmox hosts. With one host, leave `BOX2_VMS` empty; the second box stays, but is empty.
- `SPLIT_METRIC` is optional. It splits the PC's traffic into home network and internet, and needs a custom counter on
  the PC. Without it you get a single line.
