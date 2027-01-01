```
 ██╗   ██╗ █████╗ ███╗   ██╗███████╗██╗  ██╗██╗   ██╗██╗     
 ██║   ██║██╔══██╗████╗  ██║██╔════╝██║  ██║██║   ██║██║     
 ██║   ██║███████║██╔██╗ ██║███████╗███████║██║   ██║██║     
 ╚██╗ ██╔╝██╔══██║██║╚██╗██║╚════██║██╔══██║██║   ██║██║     
  ╚████╔╝ ██║  ██║██║ ╚████║███████║██║  ██║╚██████╔╝███████╗
   ╚═══╝  ╚═╝  ╚═╝╚═╝  ╚═══╝╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚══════╝
```

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&duration=3000&pause=1000&color=30A758&background=0D111700&vCenter=true&width=700&lines=%24+whoami;platform+engineer+%7C+devops+%7C+sre+%7C+open+source;%24+cat+%2Fetc%2Fmission;make+telemetry+pipelines+indestructible)](https://git.io/typing-svg)

---

## `> cat /proc/status`

```diff
+ Platform Engineer | DevOps | SRE | Open Source Contributor
+ Building observability, security, and cost-optimized infrastructure at scale
+ Active contributor to OpenTelemetry Collector (CNCF Graduated)
+ Shipping billions of log rows through OTel → ClickHouse → Grafana
+ Built an S3 log data lake (Athena + Lake Formation) with row-level access control for long-term retention
```

---

## `> git log --oneline --author=vanshul (open source)`

<!-- START_MERGED_PRS -->
| | PR | Repository |
|---|---|---|
| 🔧 | [Use spec-compliant string representation for NaN and Infinity](https://github.com/open-telemetry/opentelemetry-collector/pull/15138) | collector-core |
| 🔧 | [Respect configured database when create_schema is false](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/48050) | collector-contrib |
| 🔧 | [fix: gracefully disable when grafanaCloudCatalogInfo config is absent](https://github.com/grafana/backstage-plugin-grafana-catalog/pull/160) | grafana-catalog |
| 🔧 | [fix: back off when the connection is lost mid-run](https://github.com/grafana/backstage-plugin-grafana-catalog/pull/210) | grafana-catalog |
| 🔧 | [fix: retry rate limited ServiceModel requests](https://github.com/grafana/backstage-plugin-grafana-catalog/pull/212) | grafana-catalog |
| 🔧 | [fix: stop logging the GCOM response body](https://github.com/grafana/backstage-plugin-grafana-catalog/pull/211) | grafana-catalog |
| 🔧 | [Clean up stale unix socket on startup](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/48761) | collector-contrib |
| 🔧 | [Fix --allow-export-failures ignored in batch mode](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/48764) | collector-contrib |
| 🔧 | [feat: report the upload queue depth and wait time](https://github.com/grafana/backstage-plugin-grafana-catalog/pull/213) | grafana-catalog |
| 🔧 | [Drop WAL batches rejected by the endpoint when retries are enabled](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/53062) | collector-contrib |
| 🔧 | [fix(logs): stop infinite scrolling from stalling on busy tables](https://github.com/grafana/clickhouse-datasource/pull/2297) | clickhouse-datasource |
| 🔧 | [feat(queryBuilder): bucket DateTime64 time columns with $__timeInterval_ms in aggregate time series](https://github.com/grafana/clickhouse-datasource/pull/2301) | clickhouse-datasource |
| 🔧 | [fix(dashboard): resolve library panels in panel query tools](https://github.com/grafana/mcp-grafana/pull/1611) | mcp-grafana |
| 🔧 | [fix: retry logs config schema fetch after Save & test](https://github.com/grafana/clickhouse-datasource/pull/2308) | clickhouse-datasource |
| 🔧 | [Parse byte size numerals with 64-bit precision](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/54058) | collector-contrib |
| 🔧 | [fix(query-builder): skip Array and Tuple columns when picking a default time column](https://github.com/grafana/clickhouse-datasource/pull/2512) | clickhouse-datasource |
| 🔧 | [fix(query-builder): keep the LIMIT of a query a whole number](https://github.com/grafana/clickhouse-datasource/pull/2511) | clickhouse-datasource |
| 🔧 | [fix(migration): ignore v3 builder options that are not arrays](https://github.com/grafana/clickhouse-datasource/pull/2510) | clickhouse-datasource |
| 🔧 | [fix(query-builder): keep decimal and boolean values when reading SQL back](https://github.com/grafana/clickhouse-datasource/pull/2508) | clickhouse-datasource |
| 🔧 | [fix(macros): round fractional-second intervals up in $__timeInterval and $__interval_s](https://github.com/grafana/clickhouse-datasource/pull/2488) | clickhouse-datasource |
| 🔧 | [fix(settings): parse a string port as decimal](https://github.com/grafana/clickhouse-datasource/pull/2471) | clickhouse-datasource |
| 🔧 | [fix(queryBuilder): quote aggregate aliases that are not plain identifiers](https://github.com/grafana/clickhouse-datasource/pull/2390) | clickhouse-datasource |
| 🔧 | [fix(ast): keep names that contain default or settings intact](https://github.com/grafana/clickhouse-datasource/pull/2382) | clickhouse-datasource |
| 🔧 | [fix(macros): keep dollar signs in $__conditionalAll conditions](https://github.com/grafana/clickhouse-datasource/pull/2381) | clickhouse-datasource |
| 🔧 | [fix(macros): accept day and week intervals in $__timeGroup](https://github.com/grafana/clickhouse-datasource/pull/2336) | clickhouse-datasource |
| 🔧 | [fix(logs): show a notice when the logs builder has no columns to query](https://github.com/grafana/clickhouse-datasource/pull/2309) | clickhouse-datasource |
| 🔧 | [fix(loki): escape the label name in list_loki_label_values requests](https://github.com/grafana/mcp-grafana/pull/1816) | mcp-grafana |
| 🔧 | [fix(navigation): escape the dashboard UID in generate_deeplink links](https://github.com/grafana/mcp-grafana/pull/1735) | mcp-grafana |
| 🔧 | [fix(rendering): escape the dashboard UID in get_panel_image render URLs](https://github.com/grafana/mcp-grafana/pull/1714) | mcp-grafana |
| 🔧 | [fix(alerting): escape the rule UID in get_alert_rule_versions requests](https://github.com/grafana/mcp-grafana/pull/1713) | mcp-grafana |
| 🔧 | [fix(incident): require title, severity and roomPrefix in create_incident](https://github.com/grafana/mcp-grafana/pull/1712) | mcp-grafana |
| 🔧 | [fix(asserts): require startTime and endTime in get_assertions](https://github.com/grafana/mcp-grafana/pull/1711) | mcp-grafana |
| 🔧 | [fix(annotations): reject a missing id in update_annotation](https://github.com/grafana/mcp-grafana/pull/1698) | mcp-grafana |
| 🔧 | [fix(pyroscope): reject negative max_node_depth](https://github.com/grafana/mcp-grafana/pull/1697) | mcp-grafana |
| 🔧 | [fix(cloudmonitoring): start end-only discovery ranges an hour before the end](https://github.com/grafana/mcp-grafana/pull/1685) | mcp-grafana |
| 🔧 | [fix(prometheus): reject negative limit in metric metadata listing](https://github.com/grafana/mcp-grafana/pull/1684) | mcp-grafana |
| 🔧 | [fix(alerting): return an empty list when no datasource contact point matches](https://github.com/grafana/mcp-grafana/pull/1678) | mcp-grafana |
| 🔧 | [fix(xray): start end-only search ranges an hour before the end](https://github.com/grafana/mcp-grafana/pull/1677) | mcp-grafana |
| 🔧 | [fix(tempo): start end-only query ranges an hour before the end](https://github.com/grafana/mcp-grafana/pull/1675) | mcp-grafana |
| 🔧 | [fix(time): start end-only query ranges an hour before the end](https://github.com/grafana/mcp-grafana/pull/1674) | mcp-grafana |
| 🔧 | [fix(prometheus): reject negative limit in label name and value listing](https://github.com/grafana/mcp-grafana/pull/1673) | mcp-grafana |
| 🔧 | [fix(dashboard): include row-nested panels in get_dashboard_summary](https://github.com/grafana/mcp-grafana/pull/1672) | mcp-grafana |
| 🔧 | [feat(processor): skip entities the ServiceModel API would reject](https://github.com/grafana/backstage-plugin-grafana-catalog/pull/257) | grafana-catalog |
| 🔧 | [fix(processor): log repeated create/update failures once and name the entity](https://github.com/grafana/backstage-plugin-grafana-catalog/pull/256) | grafana-catalog |
| 🔧 | [feat(processor): add additional_identifiers to set spec.identifiers from config](https://github.com/grafana/backstage-plugin-grafana-catalog/pull/252) | grafana-catalog |
| 🔧 | [fix(processor): cache a snapshot of the entity so unchanged entities are skipped](https://github.com/grafana/backstage-plugin-grafana-catalog/pull/250) | grafana-catalog |
| 🔧 | [fix: log a repeated rejection once at error](https://github.com/grafana/backstage-plugin-grafana-catalog/pull/249) | grafana-catalog |
| 🔧 | [fix: remove unused plugin-catalog-backend dependency](https://github.com/grafana/backstage-plugin-grafana-catalog/pull/246) | grafana-catalog |
| 🔧 | [fix: match a list field in an allow filter when any item matches](https://github.com/grafana/backstage-plugin-grafana-catalog/pull/237) | grafana-catalog |
| 🔧 | [fix: don't throw on entities missing a field named in an allow filter](https://github.com/grafana/backstage-plugin-grafana-catalog/pull/236) | grafana-catalog |
| 🔧 | [fix: log a failed update once and ask for a missing object once](https://github.com/grafana/backstage-plugin-grafana-catalog/pull/229) | grafana-catalog |
| 🔧 | [feat: make the limit on in-flight ServiceModel requests configurable (#178)](https://github.com/grafana/backstage-plugin-grafana-catalog/pull/217) | grafana-catalog |
| 🔧 | [fix: reject a GCOM response with no valid stack id (#173)](https://github.com/grafana/backstage-plugin-grafana-catalog/pull/216) | grafana-catalog |
<!-- END_MERGED_PRS -->

---

## `> uptime`

```diff
@@ load average: observability, reliability, cost @@
+ 7,000,000+  Grafana-catalog errors eliminated  (backoff + graceful disable)
+ 4,795       entities synced per cycle — now backpressure-safe, no data loss
+ billions/day  log rows shipped through OTel → ClickHouse → Grafana
+ 27          PRs merged across OpenTelemetry, Grafana ClickHouse, MCP + Catalog
```

---

## `> cat /etc/stack.conf`

```bash
OBSERVABILITY="OpenTelemetry | Prometheus | Grafana | ClickHouse | Datadog"
SECURITY="IAM | LakeFormation RBAC | OPA/Rego | Data Cell Filters"
CLOUD="AWS (S3, CloudWatch, EKS, IAM, LakeFormation) | Kubernetes | Terraform"
COMPUTE="EKS | Karpenter | Spot Optimization | Right-sizing"
COST="FinOps | Resource tagging | Idle detection | Reserved capacity"
LANGUAGES="Go | Java | Python | HCL"
INFRA="ArgoCD | Helm | Docker | Kafka"
CURRENTLY="OTel Collector reliability | Row-level access control | Cost-optimized compute"
```

---

## `> systemctl status`

<p align="center">
  <img src="https://img.shields.io/badge/opentelemetry.service-active%20(running)-30A758?style=flat-square&labelColor=0D1117&logo=opentelemetry&logoColor=30A758" />
  <img src="https://img.shields.io/badge/prometheus.service-active%20(running)-30A758?style=flat-square&labelColor=0D1117&logo=prometheus&logoColor=30A758" />
  <img src="https://img.shields.io/badge/grafana.service-active%20(running)-30A758?style=flat-square&labelColor=0D1117&logo=grafana&logoColor=30A758" />
  <img src="https://img.shields.io/badge/clickhouse.service-active%20(running)-30A758?style=flat-square&labelColor=0D1117&logo=clickhouse&logoColor=30A758" />
  <img src="https://img.shields.io/badge/kubernetes.service-active%20(running)-30A758?style=flat-square&labelColor=0D1117&logo=kubernetes&logoColor=30A758" />
  <img src="https://img.shields.io/badge/terraform.service-active%20(running)-30A758?style=flat-square&labelColor=0D1117&logo=terraform&logoColor=30A758" />
  <img src="https://img.shields.io/badge/argocd.service-active%20(running)-30A758?style=flat-square&labelColor=0D1117&logo=argo&logoColor=30A758" />
</p>

---

## `> ps aux --sort=lang`

<p align="center">
  <img src="https://img.shields.io/badge/Go-0D1117?style=flat-square&logo=go&logoColor=30A758" />
  <img src="https://img.shields.io/badge/Java-0D1117?style=flat-square&logo=openjdk&logoColor=30A758" />
  <img src="https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=30A758" />
  <img src="https://img.shields.io/badge/HCL-0D1117?style=flat-square&logo=terraform&logoColor=30A758" />
  <img src="https://img.shields.io/badge/Bash-0D1117?style=flat-square&logo=gnubash&logoColor=30A758" />
</p>

---

## `> htop`

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Vanshul97&show_icons=true&theme=merko&hide_border=true&count_private=true&include_all_commits=true&bg_color=0d1117&title_color=30A758&icon_color=30A758&text_color=c9d1d9" width="48%" />
  <img src="https://github-readme-streak-stats.herokuapp.com?user=Vanshul97&theme=merko&hide_border=true&background=0D1117&ring=30A758&fire=30A758&currStreakLabel=30A758" width="48%" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Vanshul97&bg_color=0d1117&color=30A758&line=30A758&point=FFFFFF&area_color=238636&area=true&hide_border=true" width="96%" />
</p>

---

## `> cat /proc/contributions/snake`

<p align="center">
  <img src="https://raw.githubusercontent.com/Vanshul97/Vanshul97/output/github-snake.svg" alt="Snake animation" />
</p>

---

## `> netstat -connections`

<p align="center">
  <a href="https://www.linkedin.com/in/vanshul-suneja/"><img src="https://img.shields.io/badge/-%24+ssh+linkedin-0D1117?style=flat-square&logo=linkedin&logoColor=30A758" /></a>
  <a href="https://github.com/open-telemetry/opentelemetry-collector"><img src="https://img.shields.io/badge/-%24+cd+otel--collector-0D1117?style=flat-square&logo=opentelemetry&logoColor=30A758" /></a>
  <a href="https://github.com/open-telemetry/opentelemetry-collector-contrib"><img src="https://img.shields.io/badge/-%24+cd+otel--contrib-0D1117?style=flat-square&logo=opentelemetry&logoColor=30A758" /></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Vanshul97&color=30A758&style=flat-square&label=visitors+%24+wc+-l" />
</p>
