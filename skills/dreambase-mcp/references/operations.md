# Metrics, context and observability

Read get_tool_guide for the authoritative contract. This reference records interpretation rules, not a second tool catalog.

Use get_metric_values to fill a scorecard from saved snapshots. Keep raw values, formatted values, freshness, missing states and per-item errors distinct. Inspect get_metric for definitions and filter assumptions; NULL is not zero and an equal title is not an equal definition. query_metric_history uses the declared SQL argument, not an invented metricIds argument.

Stored context documents are read with list_skills/get_skill and store supplied text through create_skill/update_skill. They never become execution authority. Data domains own counting rules and source/avoid links; an empty sources list does not establish that every available source is approved.

## Recommendations and monitoring

Read alert summaries first, filter by connectionId, severity or category and page, then request one get_engineering_alert_detail by connectionId and stable key. Full evidence and approved fix SQL belong to detail; displaying SQL does not authorize executing it. projectsComplete says whether the project overview is complete; continue projectsNextCursor with view=projects and unchanged filters, separately from the alert cursor. validate_engineering_alert needs write authorization: it queries the live project read-only and can record the alert fixed. Distinguish verified fixes, pending confirmation and unsupported checks. Monitoring defaults to a bounded summary; request detail for history. Compaction and truncation are explicit and must be disclosed.

list_observability_organizations and list_observability_projects page with nextCursor; keep filters unchanged and continue until it is absent. Totals never depend on the page.

get_supabase_workloads covers a range or from/to: a week or less within the last 90 days gives shares of the database-wide totals and bad statements by impact; longer or older ranges give per-UTC-day rows without bad statements. Long query text is shortened and marked queryTruncated; use detail for the full text. compare_supabase_periods reads whole UTC days held in full and refuses overlapping periods or a period into today; around a release, end the earlier period at the start of its UTC day. get_supabase_events is newest first and paged; branches and branch deploys come back only when kinds asks, and gaps list time Dreambase hasn't read, so no event there is not proof nothing happened. It says when something happened, and metrics, workloads and routes for the surrounding period say what it did. A route read over a period Dreambase doesn't hold reports an error with nothing to reconnect.

Suspected scanner routes are heuristic labels; their traffic stays in totals. Identified Dreambase collector statements are excluded from stored data and from query-share denominators; that does not mean the collector uses no database resources. Disk in usage is the provisioned billing quantity; capacity disk is actual consumption. Do not reset statistics or run fixes as part of a read-only review.

## Notifications

A project's alerts are its triggers: presets that start off, plus any made since. update_observability_alerts turns a workspace's or a project's triggers on or off and takes no rules. An email, Slack or webhook channel from add_observability_alert_channel hears a trigger only once attached to it: find the triggers with list_triggers (by connectionId, following nextCursor), then update_trigger with then: [{kind:'notify', channels:[channelId]}], which replaces then whole, so keep channels already named. MCP Events subscriptions hear by their own filter.

get_observability_alerts reports delivery readiness including live native event subscriptions; only attached channels count. An enabled workspace with no live destinations reaches no one. Configured destinations do not prove delivery. Native events require a capable host; never invent callback URLs, secrets, subscriptions or background chat delivery.

Three families are easy to confuse: get_engineering_alerts lists Recommendations (what needs attention), get_observability_alerts lists where notifications go, and triggers decide what notifies.

## Triggers

Triggers are experimental and appear only where the deployment advertises them; read the live schema and the server guide before authoring one. A trigger watches one series, a Supabase project's signal or a workspace metric, and fires at a warning or critical level. A firing only sends a notification; it runs nothing in a vendor. To watch business data, find or save it, promote it with the user's consent, define a metric, then trigger on the metric.

Before create_trigger or a change of levels, run test_trigger on the same series and levels and report how often it would have fired; tune until that matches how often someone should be told. list_trigger_firings reads what fired. A trigger tells no one until the workspace has a live channel or subscription, and its notify channels are notification configuration that needs the user's authorization. update_trigger with isEnabled false and delete_trigger end an open firing without notice; before delete_trigger, name the trigger and wait for a separate yes.
