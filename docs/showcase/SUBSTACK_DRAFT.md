<p align="center"><img src="datatribe-logo.png" alt="DataTribe logo" width="120"></p>

# We built a digital twin of Orion from public data

*How we simulated the Artemis II telemetry NASA doesn't publish, and checked it against what
NASA and JPL do*

Chanukya Pekala, Eveliina Vesala, Rafaela Schroeder · DataTribe · December 2026

> **Draft for Substack.** Text in `[brackets]` is still to write. Upload the images separately
> in Substack's editor; they are all in this folder.

---

In April 2026, Artemis II flew four astronauts around the Moon and back in ten days. You could
follow the trip on NASA's live tracker, but one thing you couldn't see was the spacecraft
itself: how warm Orion's electronics were, how full its batteries were, whether its radio could
reach Earth, how much radiation the crew was taking. That onboard telemetry isn't public.

So we built it. Over the autumn, our DataTribe team built a **digital twin** of Orion: a
simulation that flies the real Artemis II trajectory, computes what the spacecraft's systems
would be doing second by second, and puts those numbers side by side with the data NASA and JPL
do publish. It runs as a public, monitored demo on a single cloud server.

This post is the story of how it works, what we changed from our original plan and what we'd
tell anyone trying something similar.

## Real data and synthetic data

The whole project rests on one distinction, and the dashboard labels every chart with it.

- **Real data** is what NASA and JPL publish. NASA's trajectory file drives our simulation.
  JPL's independent record of Orion's path is the ground truth we check against. The Moon's
  position, the Deep Space Network antennas and space weather add context.
- **Synthetic data** is what we simulate: thermal, power, communications and radiation. Every
  simulated record is checked against a written data contract before it is stored.

Being honest about which is which mattered more than we expected. A chart of "Orion's battery"
looks just as convincing whether it comes from NASA or from our model, so each chart carries a
Real, Synthetic or Placeholder badge.

**8** data sources · **5** physics models · **29** API endpoints · **5** dashboard pages ·
**142** test files

## How it's built

Two streams of data feed one database.

The **real data** arrives in batches. Eight small ingest jobs, scheduled by Airflow, fetch NASA
and JPL APIs and files. The **synthetic data** arrives one tick per second: the simulator follows
NASA's trajectory, runs the physics models and publishes each tick through Redpanda, a
Kafka-compatible message broker. A consumer writes it to the database.

Both land in TimescaleDB (PostgreSQL built for time series), hosted as UpCloud Managed
PostgreSQL. A FastAPI backend serves it, and the Streamlit dashboard only ever talks to the
backend, never to the database.

The whole demo uses two UpCloud services: one Cloud Server, which runs every container with
Docker Compose behind UpCloud's firewall, and a Managed PostgreSQL database with TimescaleDB,
reached over UpCloud's private network.

![Deployment on UpCloud: one Cloud Server running Docker Compose and a Managed PostgreSQL database](upcloud-architecture.png)

*Real data is fetched daily, synthetic data arrives one tick per second, and both meet in the
managed database. The dashed line: the trajectory file ships with the simulator.*

## Two rhythms

The two halves of the system work at very different speeds, and keeping them separate made both
simpler.

**Real data: once a day**

1. Fetch an API or a file.
2. Upsert it into that source's own table.
3. Serve it, badged Real.

Airflow runs the jobs one at a time, because JPL asks for one request at a time, and refreshes
them daily.

**The simulator: once a second**

1. Find where Orion is on NASA's path.
2. Run the thermal, power, comms and radiation models.
3. Validate the result against the contracts and publish it.

For the demo, the simulator replays the mission at 60× speed on a loop, so the whole ten-day trip
passes in a few hours.

## What you see

The dashboard's first page answers the simplest question: **where is Orion?** You can watch the
simulation live or drag a slider to replay the flight. Distance, speed and mission stage are in
plain language ("about 32 Earths lined up in a row"), because we wanted people without a space
background to enjoy it too.

![The Mission page of the Digital Twin dashboard](mission.png)

*The Mission page: where Orion is, live or replayed, and which stage of the mission it's in.*

The map is the heart of it. The real path Orion flew is drawn in blue, and our simulation in
orange on top. When the twin is working, you barely see the blue.

![Top-down map: real path in blue, simulated path in orange](mission-map.png)

*Real path (blue) vs simulated (orange), seen from above Earth.*

Other pages go inside the spacecraft. **Spacecraft health** shows the simulated electronics
temperature, battery charge and solar power, with Earth's and the Moon's shadows shaded.
**Radiation journey** follows the dose at one cabin sensor through the radiation belts and deep
space, next to real solar particle data. **Space environment** shows which Deep Space Network
antenna could reach Orion, and the radio blackout behind the Moon.

![The Spacecraft health page](health.png)

*Spacecraft health: simulated temperature and battery. The battery dips each time Orion passes
through a shadow.*

## How close is the twin?

A twin is only useful if it matches reality. Our check: compare the simulated position with JPL's
published one at the same moment. Over 209 comparisons the typical difference is 0.0 km and the
largest 14.4 km, on a trip that goes more than 400,000 km from Earth.

![The Model accuracy page: distance between simulated and real position](accuracy.png)

*Distance between the simulated and real position across the flight.*

It didn't start that way. Our first comparison put the twin about 159,000 km from the real Orion,
and the cause wasn't physics. JPL's Horizons system gives positions by default relative to the
plane of Earth's orbit, tilted 23.44° from the Earth-centred frame we used, and stamps them in a
time scale about 69 seconds away from UTC. Two request parameters fixed it.

> **Lesson:** before you debug the model, check the frame and the clock.


## Running it like a real service

We wanted the public demo to be something we could leave running, not something that works only
during a presentation. So it's monitored like a small production service:

- **HTTPS, and only the dashboard is public.** Everything else stays behind the server.
- **Managed database** on UpCloud, with backups included.
- **Email alerts** from a private Grafana dashboard when the pipeline, the real data or Airflow
  fails.
- **A host check** for disk space, containers and the public site, which pings an external
  service so we know if the server itself goes quiet.

![The private Grafana "Telemetry ops" dashboard](grafana-status.png)

*The private Grafana "Telemetry ops" dashboard behind the demo.*

## Four months, five phases

![Project timeline, August to November 2026](timeline.png)

August to October went into the foundation: data contracts, data sources and the API. Early
November brought the dashboard, with real and simulated paths finally lined up. The public
deployment came in the middle of November (Docker, Airflow, HTTPS and CI). Then came the physics,
with the comms, antenna visibility and radiation models, and a last week of polish: the dashboard
story, alerts and documentation. By the end we had the system running end to end, a monitored
public demo and automated checks on every pull request.

## What we changed from the plan

Our original plan, written in July with UpCloud, was a textbook big-data platform: a Kubernetes
cluster, Kafka, Spark and object storage. We built something much smaller, and each change came
from the same question: does the data actually need it?

- **Kubernetes → one server with Docker Compose.** There was too little data for a cluster.
- **Kafka → Redpanda.** Same Kafka API, but one process with a fixed memory budget.
- **Spark → plain Python models.** No measured limit needed Spark.
- **250 GB of object storage → none.** The data is tens of megabytes.
- **Managed PostgreSQL + TimescaleDB stayed,** sized down to the data (2 GiB / 10 GiB instead of
  4 GB / 50 GB).
- **Grafana-only dashboards → Streamlit for the public, Grafana for operations.** We wanted story
  pages that non-experts could follow.

**€126 → from €34** per month, planned vs list price · public demo live on **16 November**

The smaller platform cost about a quarter of the plan. It also left time for the parts people
actually see: the physics and the dashboard.


## Lessons from deploying it

Most of our surprises came from the cloud, not the code. Some are specific to UpCloud, and most
apply anywhere:

- **Check database extensions first.** UpCloud's managed PostgreSQL offers TimescaleDB. AWS RDS
  and Google Cloud SQL don't, so the choice of provider can be decided by one extension.
- **UDP needs reply rules.** Our firewall silently dropped DNS and NTP replies, and builds failed
  in confusing ways. AWS security groups track UDP replies for you; not every firewall does.
- **Docker skips ufw.** Published Docker ports bypass the host firewall. We publish only the web
  server and use the cloud firewall as a second layer. This is true on any VM running Docker.
- **Plan to host your own monitoring.** There's no managed Grafana on UpCloud, so we run Grafana
  ourselves plus a free external heartbeat.
- **Send mail on port 587.** Port 25 is blocked, as it is on AWS and Google Cloud.

We also kept the documentation honest as we went: an entry README, a run guide, architecture docs,
deploy and monitoring guides, and five short decision records that explain why things are the way
they are. Future-us has already thanked past-us more than once.

## What's still missing

A digital twin is never finished, and we'd rather be clear about the gaps:

- **Anomaly detection** is a placeholder. The pipeline has room for it, but nothing is detected or
  learned yet.
- **The physics is simplified.** There's no attitude (Orion never turns), the power load is
  fixed, the radio uses only the Deep Space Network, and the mission timeline is still a draft.

## Wrapping up

We set out to build something that looked like a big-data platform and ended up with something
better: a small, honest system that does one thing well. It flies a spacecraft we can't see along
a path we can, and it tells you which is which.


