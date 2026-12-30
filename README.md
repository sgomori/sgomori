# Steve Gomori

I build systems other people rely on every day, most recently a multi-tenant SaaS platform I have
maintained and evolved for twelve years. These days most of the building happens through Claude
Code, which moves my work from writing every line to making the architecture and interface calls and
holding the bar on what actually gets committed. The projects pinned below were built that way,
against real data and real use rather than as demos.

## Training Insights

Training Insights is one system across three repos.
[training-insights](https://github.com/sgomori/training-insights) is a Rails 8 app whose primary
artifact is an MCP server: analytical tools over one runner's training history, covering training
load, pace progression, race readiness, and what a single run looked like from the inside. The tools
return shaped aggregations rather than raw rows or finished verdicts, which leaves the reasoning to
whichever client is asking. [fit-pipeline](https://github.com/sgomori/fit-pipeline) is the Python
side, parsing Garmin FIT files and computing the metrics behind those tools: aerobic decoupling,
efficiency factor, cardiac drift, training stress, zone distributions. A third component, a set of
n8n workflows automating ingestion, is still private while it is in development. There is no Strava
and no Garmin API anywhere in it - FIT files come straight out of Garmin Connect, so the data stays
mine. The live instance is [training.stevegomori.ca](https://training.stevegomori.ca), and the site
there is one client of the MCP server rather than the point of it.

## Stack

Production, years deep: PHP (CakePHP and CodeIgniter), JavaScript, MySQL, REST API design,
DigitalOcean and Linux administration.

Currently building with: Rails, Hotwire, Tailwind, Python, MCP server design, n8n, and Claude Code
for agentic development workflows.

More at [www.stevegomori.ca](https://www.stevegomori.ca).
