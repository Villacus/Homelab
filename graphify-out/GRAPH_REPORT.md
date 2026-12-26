# Graph Report - Homelab  (2026-12-26)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 707 nodes · 726 edges · 48 communities (43 shown, 5 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `b3c635fa`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21
- Community 22
- Community 23
- Community 24
- Community 25
- Community 26
- Community 27
- Community 28
- Community 29
- Community 30
- Community 31
- Community 32
- Community 33
- Community 34
- Community 35
- Community 36
- Community 37
- Community 38
- Community 39
- Community 40
- Community 41
- Community 42
- Community 43
- Community 44
- Community 45
- Community 46
- Community 47

## God Nodes (most connected - your core abstractions)
1. `environment` - 24 edges
2. `outputs` - 15 edges
3. `widgets` - 15 edges
4. `musikat` - 14 edges
5. `samba` - 13 edges
6. `minecraft` - 13 edges
7. `pihole` - 12 edges
8. `navidrome` - 12 edges
9. `komodo-core` - 11 edges
10. `satisfactory-server` - 11 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Import Cycles
- None detected.

## Communities (48 total, 5 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.05
Nodes (43): container_name, depends_on, deploy, environment, image, logging, ports, restart (+35 more)

### Community 1 - "Community 1"
Cohesion: 0.05
Nodes (41): resources, container_name, depends_on, deploy, environment, image, init, logging (+33 more)

### Community 2 - "Community 2"
Cohesion: 0.05
Nodes (39): outputs, runs-on, steps, jobs, detect-changes, trigger-webhooks, name, on (+31 more)

### Community 3 - "Community 3"
Cohesion: 0.06
Nodes (34): container_name, deploy, image, logging, networks, restart, volumes, resources (+26 more)

### Community 4 - "Community 4"
Cohesion: 0.06
Nodes (33): resources, FTLCONF_webserver_api_password, FTLCONF_webserver_port, TZ, cpus, memory, driver, options (+25 more)

### Community 5 - "Community 5"
Cohesion: 0.06
Nodes (30): branding, app-name, logo-text, size, widgets, pages, columns, name (+22 more)

### Community 6 - "Community 6"
Cohesion: 0.07
Nodes (26): resources, cpus, memory, driver, options, external, name, name (+18 more)

### Community 7 - "Community 7"
Cohesion: 0.07
Nodes (26): resources, TZ, image, restart, volumes, cpus, memory, driver (+18 more)

### Community 8 - "Community 8"
Cohesion: 0.08
Nodes (23): resources, cpus, memory, driver, options, container_name, deploy, environment (+15 more)

### Community 9 - "Community 9"
Cohesion: 0.08
Nodes (24): API_HOST, API_PORT, AUDIO_QUALITY, CORS_ORIGINS, DEFAULT_METADATA_PROVIDER, DOWNLOAD_DIR, FORWARDED_ALLOW_IPS, NAVIDROME_API_URL (+16 more)

### Community 10 - "Community 10"
Cohesion: 0.08
Nodes (23): resources, cpus, memory, driver, options, name, max-file, max-size (+15 more)

### Community 11 - "Community 11"
Cohesion: 0.09
Nodes (22): resources, cpus, memory, driver, options, max-file, max-size, limits (+14 more)

### Community 12 - "Community 12"
Cohesion: 0.10
Nodes (20): resources, PIHOLE_PASSWORD, TZ, container_name, deploy, environment, image, logging (+12 more)

### Community 13 - "Community 13"
Cohesion: 0.10
Nodes (19): container_name, deploy, environment, image, logging, ports, restart, volumes (+11 more)

### Community 14 - "Community 14"
Cohesion: 0.10
Nodes (19): resources, cpus, memory, driver, options, name, container_name, deploy (+11 more)

### Community 15 - "Community 15"
Cohesion: 0.10
Nodes (19): resources, cpus, memory, driver, options, max-file, max-size, limits (+11 more)

### Community 16 - "Community 16"
Cohesion: 0.11
Nodes (18): resources, container_name, deploy, environment, image, logging, ports, restart (+10 more)

### Community 17 - "Community 17"
Cohesion: 0.12
Nodes (16): resources, cpus, memory, driver, options, max-file, max-size, limits (+8 more)

### Community 18 - "Community 18"
Cohesion: 0.13
Nodes (14): resources, container_name, deploy, environment, image, ports, restart, volumes (+6 more)

### Community 19 - "Community 19"
Cohesion: 0.13
Nodes (14): resources, cpus, memory, name, limits, services, uptime-kuma, container_name (+6 more)

### Community 20 - "Community 20"
Cohesion: 0.15
Nodes (12): resources, cpus, memory, name, container_name, deploy, environment, image (+4 more)

### Community 21 - "Community 21"
Cohesion: 0.17
Nodes (12): context, dockerfile, build, command, container_name, CORS_ORIGINS, networks, ports (+4 more)

### Community 22 - "Community 22"
Cohesion: 0.20
Nodes (10): deploy, resources, deploy, cpus, memory, deploy, deploy, deploy (+2 more)

### Community 23 - "Community 23"
Cohesion: 0.31
Nodes (10): logging, logging, driver, options, max-file, max-size, logging, logging (+2 more)

### Community 24 - "Community 24"
Cohesion: 0.22
Nodes (9): disable, container_name, depends_on, healthcheck, image, ports, restart, volumes (+1 more)

### Community 25 - "Community 25"
Cohesion: 0.25
Nodes (8): container_name, environment, image, networks, ports, restart, volumes, bazarr

### Community 26 - "Community 26"
Cohesion: 0.25
Nodes (8): container_name, environment, image, networks, ports, restart, volumes, jellyfin

### Community 27 - "Community 27"
Cohesion: 0.25
Nodes (8): container_name, environment, image, networks, ports, restart, volumes, prowlarr

### Community 28 - "Community 28"
Cohesion: 0.25
Nodes (8): container_name, environment, image, networks, ports, restart, volumes, qbittorrent

### Community 29 - "Community 29"
Cohesion: 0.25
Nodes (8): container_name, environment, image, networks, ports, restart, volumes, radarr

### Community 30 - "Community 30"
Cohesion: 0.25
Nodes (8): sonarr, container_name, environment, image, networks, ports, restart, volumes

### Community 31 - "Community 31"
Cohesion: 0.29
Nodes (7): container_name, image, restart, shm_size, stop_grace_period, volumes, database

### Community 32 - "Community 32"
Cohesion: 0.29
Nodes (7): deploy, resources, deploy, cpus, memory, deploy, limits

### Community 33 - "Community 33"
Cohesion: 0.38
Nodes (7): logging, logging, driver, options, max-file, max-size, logging

### Community 34 - "Community 34"
Cohesion: 0.29
Nodes (6): external, name, name, networks, music-network, services

### Community 35 - "Community 35"
Cohesion: 0.33
Nodes (6): environment, DB_STORAGE_TYPE, POSTGRES_DB, POSTGRES_INITDB_ARGS, POSTGRES_PASSWORD, POSTGRES_USER

### Community 36 - "Community 36"
Cohesion: 0.33
Nodes (6): test, container_name, healthcheck, image, restart, redis

### Community 37 - "Community 37"
Cohesion: 0.33
Nodes (5): driver, name, networks, arrnet, services

### Community 38 - "Community 38"
Cohesion: 0.33
Nodes (6): interval, retries, start_period, test, timeout, healthcheck

### Community 39 - "Community 39"
Cohesion: 0.40
Nodes (4): name, services, volumes, model-cache

### Community 40 - "Community 40"
Cohesion: 0.40
Nodes (5): healthcheck, interval, retries, start_period, timeout

### Community 41 - "Community 41"
Cohesion: 0.40
Nodes (5): resources, cpus, memory, deploy, limits

### Community 42 - "Community 42"
Cohesion: 0.40
Nodes (5): driver, options, logging, max-file, max-size

## Knowledge Gaps
- **5 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `services` connect `Community 37` to `Community 25`, `Community 26`, `Community 27`, `Community 28`, `Community 29`, `Community 30`?**
  _High betweenness centrality (0.006) - this node is a cross-community bridge._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.05496828752642706 - nodes in this community are weakly interconnected._
- **Why does `musikat` connect `Community 21` to `Community 9`, `Community 34`, `Community 38`, `Community 41`, `Community 42`?**
  _High betweenness centrality (0.005) - this node is a cross-community bridge._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.0545876887340302 - nodes in this community are weakly interconnected._
- **Why does `environment` connect `Community 9` to `Community 21`?**
  _High betweenness centrality (0.004) - this node is a cross-community bridge._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.05384615384615385 - nodes in this community are weakly interconnected._
- **Should `Community 3` be split into smaller, more focused modules?**
  _Cohesion score 0.06218487394957983 - nodes in this community are weakly interconnected._