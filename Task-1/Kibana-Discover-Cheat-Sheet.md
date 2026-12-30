**01   START HERE**

**Kibana Discover cheat sheet**  
One row represents one stored document. A field is a named piece of information in that document. A column lets you compare the same field across rows.

| 1   Set the scope Which logs and dates? Choose a data view and a time range. |  | 2   Filter rows Which records should stay? Use the query bar or a filter. |  | 3   Choose columns What do you want to see? Show fields side by side. |
| :---- | :---- | :---- | :---- | :---- |

**Your first search in Discover**

| Goal | What to do | What to watch for |
| :---- | :---- | :---- |
| **Choose the records** | Open Discover in KQL mode. Choose a data view that includes the logs you need. | The time picker uses the data view’s time field. For older logs, set fixed start and end times. Check the date and time zone. |
| **Inspect one row** | Expand a row and look at its fields. Search the sidebar for a name such as host.name. | Searching the sidebar narrows the field list. The query bar above the results filters documents. |

**Build the table**	Use the plus beside a field name to add it.	Try @timestamp, host.name, event.dataset Drag headers to reorder. Sort the time	and event.action. If action is empty, try column oldest first to follow a sequence.	message.

| Narrow the results | Use “Filter for value” on a cell to keep matches. “Filter out value” excludes them. Check the filters above the table. | Filter pills combine with your query. A row must match both. Disable a pill to test its effect or remove it with ×. |
| :---- | :---- | :---- |

**Tidy the view**	Remove a field under Selected fields. Clear	Adding a column may replace Summary. The all selected fields to return to the default	other fields are still available when you summary in most versions.	expand a row.

**What happens when you add a destination IP?**

These four fictional records come from the server print-02. A dash means the example has no value for that field. The print service starts, opens a file, tries to contact a printer and exits.

| @timestamp | event.action | process.name | process.pid | destination.ip |
| :---- | :---- | :---- | :---- | :---- |
| 09:41:01 | start | print-service | 782 | — |
| 09:41:02 | open | print-service | 782 | — |
| 09:41:03 | connect | print-service | 782 | 192.0.2.24 |
| 09:41:04 | exit | print-service | 782 | — |

**Adding the column keeps all four rows.** You see one address and three blanks. Filter with destination.ip: \* and only the connection row remains. Remove the IP column while the filter is active and you still have one row. Clear the filter to bring back the other three.

Classic Discover • Fictional examples • Controls vary by Kibana version

2. **TIME, SOURCE & IDENTITY**

**Who did what, where and when?**  
Start with time, host and source. Then add the field that answers your next question. Field names follow Elastic Common Schema (ECS) where available. Each log source supplies its own subset.

**Where did this record come from?**

| Field | When to add it | What to expect and check |
| :---- | :---- | :---- |
| @timestamp event.created | Put events in order or investigate a delay. | Compare when the event occurred with when the collector first read it. Check how the source sets both times. |
| host.name host.ip | Group rows by computer. | One host may have several IPs. A remote client can appear under source.ip instead. |
| agent.name agent.type | Identify the collector. | The collector’s name and type, such as filebeat. It may serve many hosts. |
| event.module event.dataset | Separate mixed log sources. | A module such as nginx can supply several datasets. One example is nginx.access. |
| log.file.path | Find the log that supplied the row. | A path like /var/log/app.log. Records collected through an API or event channel may have no log file path. |

**What does this row describe?**

| Field | When to add it | What to expect and check |
| :---- | :---- | :---- |
| event.category event.type | Group similar activity. | Category is broad, such as process. Type gives a narrower label like start. A row can have several labels. |
| event.action event.outcome | Compare an action with its result. | Action names vary by source. Outcome can be success, failure, unknown or absent. Success applies only to the operation the source reported. |
| event.code event.provider | Interpret a numbered event. | Read the code with the provider that defined it. Different providers can reuse the same number. |
| message | Read the event in context. | Often a readable description. A structured record may have no message. Expand the row to see its other fields. |

**Which account was involved?**

| Field | When to add it | What to expect and check |
| :---- | :---- | :---- |
| user.name user.domain user.id | Compare identities across rows. | A name, domain and ID. A service can use its own account. The name alone cannot identify a person. |
| user.target.name user.effective.name | Check each account’s role. | Target can identify the account being changed. Effective can name the account whose privileges were requested. Check the outcome to see if the change succeeded. |

**Read the prefixes.** If an administrator resets Lee’s password, the actor and the target are different. Expand the event and look for both roles before filtering for Lee.

Elastic Common Schema • Base, event, host, agent, log and user fields

3. **PROCESSES, FILES & TRAFFIC**

**Which columns fit the question?**  
Keep the time and host visible. Pick one group below, then remove columns as they stop helping. To follow one program across different kinds of records, try filtering by host, time and process ID.

**What ran, and what did it touch?**

| Field | When to add it | What to expect and check |
| :---- | :---- | :---- |
| process.name process.executable | Identify the program. | A short name and full program path. Identical names can occur in different folders. |
| process.command\_line process.args | Check how it started. | Launch text or arguments may be missing or masked. A path may be just an argument. Check for a file event to verify access. |
| process.pid process.parent.pid | Find a program and its children. | Match a child’s parent ID to a process ID (PID) on that host at that time. PIDs repeat. Use process.entity\_id when available. |
| file.path file.name | Identify the file involved. | An open event might name /docs/menu.pdf here. The log recording that action might be /var/log/app.log in log.file.path. |
| **Which systems communicated?** |  |  |
| **Field	When to add it** |  | **What to expect and check** |
| source.ip	Locate the sending source.port	endpoint. |  | The sender’s address and port. A reply may swap the source and destination. An IP alone cannot identify a user. |
| destination.ip	Locate the receiving destination.port	endpoint. |  | The intended address and port. A port suggests a service. Check the result to verify a connection. |
| network.transport	Read the protocol and network.direction	direction. |  | Values such as tcp and outbound. Check the reporting host or sensor to understand its point of view. |
| http.request.method	Read a web request. url.path http.response.status\_code |  | For example, GET, /menu and 200. A 200 response alone cannot prove a print job finished. Some sources put all three in message. |

**Windows and Linux fields**

| Source-specific fields | When to add them | What to expect and check |
| :---- | :---- | :---- |
| winlog.computer\_name winlog.channel winlog.provider\_name | Read a Windows event in context. | Originating computer, log and provider. A different host may forward the event. |
| winlog.record\_id winlog.event\_data.TargetUserName | Find an entry or target account. | Record ID locates one entry in a log. Event code gives its type. A target account may be absent. |
| auditd.message\_type auditd.session user.audit.name | Trace Linux activity. | Audit record type, session number and login identity when resolved. Keep host and time in scope. The current user can differ from the original login identity. |

ECS, Winlogbeat and Auditbeat • Check actual names in an expanded document

4. **KQL & TROUBLESHOOTING**

**Filter without losing context**  
KQL means Kibana Query Language here. Run one example at a time in Discover’s KQL query bar. Replace sample values with values you see in your own data.

**Seven ways to narrow a search**

| KQL example | What it keeps |
| :---- | :---- |
| host.name: "print-02" | Match one host. Copy its spelling and capitalization from a row. |
| event.action: ("start" OR "exit") | Keep either action. Parentheses group the alternatives under one field. |
| host.name: "print-02" AND process.pid: 782 | Require both conditions in the same document. Limit the time range to avoid reused IDs. |
| destination.ip: \* | Keep documents with an indexed value for this field. For text fields, even an empty string can count as present. |
| NOT destination.ip: \* | Inspect the other rows. These can include useful process and file records. |
| http.response.status\_code \>= 400 | Find numeric status codes of 400 or higher. This requires a field mapped as a number. |
| message: "paper jam" | Search for a phrase in the message. Text analysis can affect matching. Other fields may carry the detail instead. |

**Watch what NOT includes.** NOT event.outcome: "success" also keeps records with no outcome. If you want explicit failures, use event.outcome: "failure".

**Why did my results change?**

| Symptom | First checks |
| :---- | :---- |
| **Zero hits** | Check the data view, time range, time zone and KQL mode. Clear the query and disable filter pills, including pinned ones. Add conditions back one at a time. |
| **Blank cells** | Expand one blank row. Look for the value in a different field or in message. Try a separate field: \* search. A blank alone cannot rule out the activity. |
| **Too many hits** | Add event.dataset and event.action as columns. Click a field name in the sidebar to preview common values. One real-world action can generate many documents. |
| **A related row vanished** | Check whether your filter requires a field the other row lacks. Keep the host and time window, then relax that condition. Compare nearby records. |
| **No field statistics** | Open a few rows and inspect their fields directly. Check the selected view and time range. An empty summary alone says little about individual documents. |

**Elastic reference links**  
[Discover columns](https://www.elastic.co/docs/explore-analyze/discover/document-explorer)	[Fields](https://www.elastic.co/docs/explore-analyze/discover/explore-fields)	[KQL](https://www.elastic.co/docs/explore-analyze/query-filter/languages/kql)	[ECS field guide](https://www.elastic.co/docs/reference/ecs/ecs-field-reference)	[Windows](https://www.elastic.co/docs/reference/beats/winlogbeat/exported-fields-winlog)	[Linux audit](https://www.elastic.co/docs/reference/beats/auditbeat/exported-fields-auditd)

Personal study guide • Created with ChatGPT • Examples use fictional records