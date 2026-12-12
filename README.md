# faraday-marketplace

The seed index for faraday cells - the operator-owned marketplace racklr-dev
ships until community cells exist (port-plan decision 12: operator-hosted
index first, no registry server). An index is nodecode's hub shape, in EDN:

```edn
{:format 1
 :cells [{:name "hello"
          :git "git@github.com:racklr-dev/faraday-cell-hello.git"
          :commit "b742cb52064cb7c00a1471f10e08d68693ad8daa"
          :description "The seed demo cell - greets, to prove a marketplace install end to end."
          :license "EPL-2.0"
          :category "demo"}]}
```

`cells.edn` at the repo root is the index. The shape matches nodecode's hub
JSON one-for-one, so the module stays dependency-free.

## Entry schema

Required: `:name` (the cell's store name), `:git` (a cloneable repo URL),
`:commit` (the full 40-char sha the cell pins at). Optional: `:path` (a
subdir of the repo whose deps.edn carries the manifest), `:description`,
`:license`, `:depends_on`, `:category`, `:min-runtime`, `:provides`.

faraday validates every entry through `faraday.cells.registry/index-problems`
before it can land - a malformed entry never reaches a store.

## How to publish

1. Ship a cell repo: a folder of Clojure declaring itself through
   `:faraday/cell` in its `deps.edn` (`:name` and `:version` required,
   `:provides` a map when present). See faraday-cell-hello for the smallest
   example.
2. Push it, and note the full commit sha you want the index to pin.
3. Add an entry to `cells.edn` here and push. faraday picks it up through
   `faraday.cells.hub`: register this repo as a source
   (`(hub/add-source! "git@github.com:racklr-dev/faraday-marketplace.git")`),
   then `hub/browse` lists it and `hub/check-update` compares installed pins
   against the index.

Updating a cell means committing a new pin here; installed cells report
`:update?` through check-update and update through the nodecode Default-
updated compare flow (old default vs local text, Keep mine / Take new).

## Seed

The seed is two entries:

- `hello` - the demo cell (racklr-dev/faraday-cell-hello). It proves the path
  end to end - index entry, pinned install, boot load, tool in the catalog -
  and is the cell the M8 console surface round-trips.
- `taskboard` - the first shareable cell extracted from faraday
  (racklr-dev/faraday-cell-taskboard): `/task` parsing and kanban rows, the
  pure core of `faraday.harness.taskboard`. Its canonical source lives in
  `faraday.cells.shareable`; the repo is generated from it, so code and repo
  never drift.
