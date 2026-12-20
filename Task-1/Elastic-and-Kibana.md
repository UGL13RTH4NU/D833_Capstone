# Elastic & Kibana

**Kibana is primarily the graphical user interface (GUI), not the SIEM itself.** However, Kibana hosts the applications through which you interact with the SIEM.

**Elastic Security** is the actual security solution that provides SIEM functionality, using several components of the Elastic Stack working together.

## **1. Which piece does what?**

| Component            | Primary function                                     |
| -------------------- | ---------------------------------------------------- |
| **Elastic Agent**    | Data collection and forwarding                       |
| **Beats**            | Specialized data collection and forwarding           |
| **Logstash**         | Log parsing, transformation and enrichment           |
| **Elasticsearch**    | Data storage, indexing, searching and analytics      |
| **Kibana**           | Graphical interface, visualization and investigation |
| **Elastic Security** | SIEM, EDR, XDR, detection and response               |
| **Elastic Defend**   | Endpoint monitoring, protection and response         |
| **Fleet**            | Centralized agent management                         |
| **ECS**              | Standardized data schema                             |

## **2. How they work together**

Simplified functional architecture. The detection engine runs through Kibana services and queries Elasticsearch; it is not necessarily a separate server. Logstash is optional.

## **3. Which component performs log correlation?**

This is where the distinction gets interesting. Several components contribute to correlation, but in different ways.

| Function                              | Responsible component             |
| ------------------------------------- | --------------------------------- |
| Collecting events                     | Elastic Agent / Beats             |
| Parsing raw logs                      | Logstash / Ingest pipelines       |
| Standardizing field names             | Elastic Common Schema (ECS)       |
| Searching across multiple log sources | Elasticsearch                     |
| Aggregating related events            | Elasticsearch                     |
| Detecting suspicious event sequences  | Elastic Security detection engine |
| Generating security alerts            | Elastic Security detection engine |
| Manually correlating events           | Analyst using Kibana              |
| Displaying correlated events          | Kibana                            |

Elasticsearch provides the underlying computational capabilities, while Elastic Security provides the security-specific detection logic.

## **4. Example of log correlation**

Suppose the following hypothetical events occur within an organization.

Individual events collected from different sources

**10:01 — Windows workstation**

Multiple failed authentication attempts

Windows Security log

**10:03 — Authentication server**

Successful authentication for the same account

Authentication log

**10:04 — Windows workstation**

Unusual PowerShell execution

Endpoint telemetry

**10:05 — Firewall**

Connection to a suspicious external IP

Firewall log

Potential correlation using detection rules

**Potential account compromise**

Related events warrant further investigation.

Individually, each event might not mean much. Collectively, they could indicate a security incident.

Elastic Security can use configured detection rules to identify relationships between these events and generate alerts. Elasticsearch performs the underlying searches, and Kibana presents the information to the analyst.

## **5. Where the query languages fit in**

Elastic actually has several query languages.

| Language      | Primary purpose                                           |
| ------------- | --------------------------------------------------------- |
| **KQL**       | Filtering and finding documents                           |
| **EQL**       | Event correlation and chronological event sequences       |
| **ES\|QL**    | Data processing, transformation, aggregation and analysis |
| **Query DSL** | Native Elasticsearch JSON-based queries                   |
| **Lucene**    | Search expressions                                        |

This distinction is worth remembering:

- **KQL:** Find events matching these conditions.
- **EQL:** Find events that occurred in this particular sequence.
- **ES|QL:** Retrieve, manipulate and analyze this collection of events.

KQL itself is primarily a filtering language, not a full-fledged event correlation language.

## **6. Comparing Elastic to other security products**

These are approximate functional equivalents, not exact one-to-one comparisons.

| Function             | Elastic          | Splunk                     | Microsoft             |
| -------------------- | ---------------- | -------------------------- | --------------------- |
| Data collection      | Elastic Agent    | Universal Forwarder        | Azure Monitor Agent   |
| Search and analytics | Elasticsearch    | Splunk Enterprise          | Azure Monitor Logs    |
| User interface       | Kibana           | Splunk Web                 | Microsoft portals     |
| SIEM                 | Elastic Security | Splunk Enterprise Security | Microsoft Sentinel    |
| EDR                  | Elastic Defend   | —                          | Defender for Endpoint |
| Query language       | KQL, EQL, ES\|QL | SPL                        | Kusto Query Language  |

Incidentally, Microsoft's KQL (Kusto Query Language) is different from Elastic's KQL (Kibana Query Language).

## **7. Kibana isn't exclusively a cybersecurity tool**

This is another important distinction. Kibana can be used for:

- Cybersecurity investigations
- Application performance monitoring
- Business analytics
- Website traffic analysis
- Infrastructure monitoring
- Operational dashboards

You could install Elasticsearch and Kibana without using any SIEM functionality whatsoever.

## **8. The simplest way to remember it**

| Component        | Think of it as...                          |
| ---------------- | ------------------------------------------ |
| Elastic Agent    | The eyes and ears                          |
| Logstash         | The translator                             |
| ECS              | The common vocabulary                      |
| Elasticsearch    | The memory and computational engine        |
| Elastic Security | The security analysis and detection system |
| Kibana           | The analyst's control panel                |
| Fleet            | The administrator of the collectors        |

**When someone says they are investigating an incident in Kibana, they are describing the interface they are using, not necessarily the underlying technology performing the investigation.**

For further reading, check out these three official resources:

[Elastic Security documentation](https://www.elastic.co/docs/solutions/security?utm_source=chatgpt.com)

[Event Query Language (EQL)](https://www.elastic.co/docs/reference/query-languages/eql?utm_source=chatgpt.com)

[Elastic Common Schema (ECS)](https://www.elastic.co/docs/reference/ecs?utm_source=chatgpt.com)

Understanding ECS will be particularly valuable when you start searching logs from multiple sources because it explains why the field names you encounter in Kibana may differ from those you encounter in Windows Event Viewer.
