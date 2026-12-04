# Incident: 2026-12-03 02-mm-ss

## Summary

Between the hour of 2 PM and 2:45 PM on 12/3/2026, 2 users encountered failures to purchase pizzas on jwt pizza. The event was triggered by a chaos test at 2 PM.

## Detection

This incident was detected when the GrafanaCall alert was triggered and I (George) was paged.

## Impact

For nearly an hour between 2 - 3 PM on 12/03/26, our users experienced this incident, and were unable to purchase pizza.

This incident affected 2 customers.

## Timeline

All times are UTC.

- _2:15_ - I received a notification that the purchasing pizza functionality on my application had failed.
- _2:20_ - I began testing it and as expected, received a 500 error. I began looking for solutions.
- _2:30_ - I decided to try searching through the dev tools on my website, and looked at the error appearing.
- _2:40_ - From here, I was able to spot the proper link to follow, which ended the chaos testing.
- _2:45_ - I then tested my application, and confirmed it worked.

## Response

After receiving a page at through Grafana at roughly 2:15 PM. I (George) responded to the issue.

## Root cause

The root cause was the chaos testing that was implemented.

## Resolution

The factory's error response, which the service passed through to the client and logged, included a URL for reporting the failure. Opening that URL told the factory to stop injecting failures. I confirmed recovery by:

1. Placing a new order successfully.
2. Watching the pizza failure metric go back to 0 and sales return on the Grafana dashboard.
3. Seeing no further factory errors in the logs.

## Prevention

This was the first incident of this kind for this deployment, and no earlier incidents shared the same root cause. The application is fully dependent on the Pizza Factory, so any future outage there would cause the same symptoms.

## Action items

1. Ensure that Grafana was working correctly. I believe the problems started at 2 PM, but it could've been earlier than that.
