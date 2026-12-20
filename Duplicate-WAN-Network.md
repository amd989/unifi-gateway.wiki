Removing the USG can leave its WAN network ("Internet 1") behind, and adopting the Gateway Lite then creates a second
one in the same WAN group. It doesn't always happen: some controllers reuse the existing WAN. Look in
**Settings → Internet**. With one WAN there's nothing to do. With a duplicate, the gateway still works and reports data, but:

| Seen with | What you see |
|---|---|
| UniFi Network 10.1.89, self-hosted in Docker | the Internet page lists the same WAN twice, as if load balanced |
| UniFi Network 10.6.109 on UniFi OS Server | the dashboard shows nothing about the gateway and the Internet page is missing: `/proxy/network/v2/api/site/default/aggregated-dashboard` and `.../wan/enriched-configuration` return HTTP 500, and `.../wan/load-balancing/status` lists "Internet 1" twice |

The controller refuses to delete or edit either network (`api.err.NoDelete`, `api.err.NoEdit`), so the old one has to be
removed in its database. Download a controller backup first (Settings → Control Plane → Backups). Your APs and switches
keep working while the controller restarts.

**Docker, with the `linuxserver/unifi-network-application` image and a separate MongoDB container.** Save this as
`unifi-wan.sh` on the Docker host. It reads the database address from the controller's own settings:

<details>
<summary><code>unifi-wan.sh</code></summary>

```sh
#!/bin/sh
# check: list the controller's WAN networks, change nothing
# fix:   back up, stop the controller, remove the WAN a deleted USG left, start the controller
set -eu
CTRL=${CTRL:-unifi-network-application} DB=${DB:-unifi-db}
URI=$(docker exec "$CTRL" sed -n 's/^db\.mongo\.uri=//p' /config/data/system.properties |
  sed -e 's/\\//g' -e 's#@[^@/?]*/#@127.0.0.1:27017/#')
[ -n "$URI" ] || { echo "no database address found in $CTRL"; exit 1; }
run() { docker exec -i "$DB" mongosh "$URI" --quiet --file /dev/stdin; }
check() {
  run <<'JS'
const w = db.networkconf.find({purpose: "wan"}).toArray();
print(w.length + " WAN network(s)");
w.forEach(n => print("-", n.name, "|", n.wan_networkgroup, "| made for", n.routing_table_id ? "the Gateway Lite" : "the old USG"));
JS
}
case "${1:-check}" in
check) check ;;
fix)
  OUT="unifi-before-wan-fix-$(date +%Y%m%d-%H%M%S).gz"
  (umask 077; docker exec "$DB" mongodump --uri="$URI" --quiet --archive --gzip > "$OUT")
  [ -s "$OUT" ] || { echo "backup failed, nothing changed"; exit 1; }
  echo "backup: $OUT"
  trap 'docker start "$CTRL" >/dev/null && echo "controller started"' EXIT
  docker stop -t 60 "$CTRL" >/dev/null && echo "controller stopped"
  run <<'JS'
const w = db.networkconf.find({purpose: "wan", wan_networkgroup: "WAN"}).toArray();
const old = w.filter(n => !n.routing_table_id), cur = w.filter(n => n.routing_table_id);
if (old.length === 1 && cur.length === 1 && String(old[0].site_id) === String(cur[0].site_id))
  print("removed: " + db.networkconf.deleteOne({_id: old[0]._id}).deletedCount);
else
  print("nothing changed: expected 1 old and 1 new WAN, found " + old.length + " and " + cur.length);
JS
  check ;;
*) echo "usage: $0 check|fix"; exit 1 ;;
esac
```

</details>

```bash
sh unifi-wan.sh check   # lists the WAN networks, changes nothing
sh unifi-wan.sh fix     # backs up the database, stops the controller, removes the old WAN, starts the controller
```

If your containers have other names than `unifi-network-application` and `unifi-db`, put them in front:
`CTRL=<controller> DB=<mongodb> sh unifi-wan.sh check`. `fix` only deletes something when it finds exactly one old and
one new WAN. The backup it writes (`unifi-before-wan-fix-*.gz`) contains the controller's settings, so keep it private.

**UniFi OS Server.** On its host:

```bash
cd /
sudo -u uosserver podman exec -it uosserver mongo --port 27117 ace    # or mongosh
```

```js
db.networkconf.find({purpose: "wan"}, {name: 1, wan_networkgroup: 1, routing_table_id: 1})
// two entries in the same wan_networkgroup: the old one (created when the USG was adopted) has no
// routing_table_id, the Gateway Lite's has one. Delete only the old one:
db.networkconf.deleteOne({_id: ObjectId("<id of the old entry>")})
```

Then restart UniFi OS Server (`sudo -u uosserver podman restart uosserver`).

Restoring a controller backup from before the first adoption and adopting again also works, but loses all later
controller changes.
