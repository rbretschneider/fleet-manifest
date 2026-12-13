# fleet-manifest

Machine-readable service manifest consumed by Nectar Mobile applications.

```
https://raw.githubusercontent.com/rbretschneider/fleet-manifest/main/manifest.json
```

Shape: `{"status": "ok|outage|maintenance", "message", "updatedAt", "apps": {"<app>": {"status", "message", "updatedAt"}}}`.
The top-level fields are the `sync` service (kept for older clients); `apps` has one entry per service.
Apps display `message` in their banner when `status != ok`.

Updated automatically by the workflow in this repository.
