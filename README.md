# lift-broken-node

A seeded failure for Lift's autofix demo. `engines.node` pins Node 18, which Railpack installs, and Next.js 16 refuses to build on it. Autofix should set `RAILPACK_NODE_VERSION=22` and redeploy; the page then shows the Node version it runs on.
