# Search sidecar maintenance

The Compose image is pinned by date and digest. Search adapters depend on external
HTML and request protocols; a healthy container can still have obsolete adapters.
Keep updates deliberate, but investigate the pinned version before adding browser
workers, proxies, retries, or custom HTTP wrappers.

## Update without restarting clients

After reviewing and updating the image pin in `docker-compose.yml`, run:

```sh
docker compose pull searxng
docker compose up -d --no-deps searxng
docker compose ps searxng
docker compose logs --since 5m --tail 80 searxng
```

Only the search sidecar is recreated. The CRW server, renderer, MCP endpoint, and
connected clients keep running. Searches during the brief replacement can fail;
verify through `crw_search` after the sidecar is healthy. To roll back, restore the
previous image pin and repeat the same commands. Retain that image until validation
is complete.

For a settings-only change, use `docker compose restart searxng`: the mounted YAML
is read at startup, and `up -d` alone does not detect edits inside bind mounts.

## Verify actual search, not just liveness

Manually check several distinct queries through the existing MCP client: English,
non-English, an exact name, a `site:` restriction, and any news/image/time filters
you use. Inspect titles and URLs for relevance. Nonempty output alone is not a
quality check. Inspect source failures directly when needed:

```sh
docker compose exec -T searxng python -c 'import json, urllib.request; d=json.load(urllib.request.urlopen("http://127.0.0.1:8080/search?q=python+documentation&format=json", timeout=15)); print(json.dumps({"results":len(d.get("results", [])), "unresponsive_engines":d.get("unresponsive_engines", [])}))'
```

The internal `/healthz` check proves liveness, not search availability. Partial
source failures are expected: usable results from another engine still succeed.
Empty results together with a source failure cause CRW's generic “The search
backend could not answer this query” error. Do not hide this by converting failures
into successful empty responses. Avoid repeated immediate retries against a
challenged engine; the sidecar already handles engine suspension.

## Language and challenge diagnosis

CRW currently defaults an omitted or empty `lang` to `en`. For multilingual research
or foreign registries, pass `lang: "all"`, or an explicit language such as `bg`.
The English restriction can exclude a correct foreign-language result even when
all participating engines are healthy.

Browser headers alone do not reproduce a browser request. Engine adapters may
also choose a different endpoint, cookies, and TLS impersonation. A browser using
the main JavaScript search page is not an equivalent check of its HTML endpoint.
Update the upstream adapters before maintaining a local imitation. Do not disable
an engine globally based on one CAPTCHA, or enable a replacement merely because
it returns links: check relevance and the query's language and source constraints.

`settings.yml` explicitly enables Google rather than relying on the upstream
default engine selection, which can disable a working adapter across releases.
Other categories and their upstream defaults remain available.
Devicons and Lucide are scoped to `icons` so catalog icons do not outrank relevant
photographs in `sources: ["images"]`. They remain accessible with
`categories: ["icons"]`.
The Art Institute catalog is similarly available through `categories: ["art"]`
instead of competing with general image results on partial keyword matches.

The September 2026 image updates those adapters without adding a service, browser
pool, persistent cache, or client configuration. CAPTCHA-free operation is not an
upstream guarantee; repeat real-query checks after an adapter update or a renewed
failure report.
