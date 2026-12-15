+++
date = "2026-12-15"
draft = false
title = "Upcoming changes to NATS server release processes"
author = "Andrew Connolly"
categories = ["Engineering"]
tags = ["NATS", "Release"]
+++

Beginning on January 15th, 2027 patch releases will only be published for the current minor version of the NATS server.

Today, NATS publishes patches for the 2.15 (N) and 2.14 lines (N-1). Starting on January 15th, 2027, only patches for N will be released. To enable smooth upgrades there will be a 30-day transition period after each new release where patches will still be available for N and N-1.

For example patches will continue to be released for the 2.15 line for 30 days after the 2.16.0 release.

We anticipate remaining on a 6-month minor release cadence, which would see 2.16.0 released in March 2027.

Please see the project’s [release workflow policy](https://github.com/nats-io/nats-server/blob/main/RELEASES.md) for additional details on preview releases and nightly builds. If you have questions, please join us in [GitHub discussions](https://github.com/nats-io/nats-server/discussions) or [NATS Slack](https://slack.nats.io).
