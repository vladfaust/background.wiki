# :warning: Note: this page is in-progress!

[Sidekiq](https://sidekiq.org/) is a well-known solution for background job processing in Ruby. Mike Perham, the Sidekiq author, spent a lot of time building a reliable set-n-go solution. However, Ruby itself is much slower than Crystal (even with the _"x3 on 3.0"_ thing). That's why Mike created a Crystal port of Sidekiq -- https://github.com/mperham/sidekiq.cr, which says in its `README`:

> Rough, initial benchmarks on OSX 10.11.5:
> 
> Runtime | RSS | Time | Throughput
> --------|-----|------|-------------
> MRI 2.3.0 | 50MB | 21.3 | 4,600 jobs/sec
> MRI/hiredis | 55MB | 19.2 | 5,200 jobs/sec
> Crystal 0.18.4 | 12MB | 5.9 | 16,900 jobs/sec

Although I don't have an access to the benchmarking code and/or the same environment, it's obvious that Crystal **is** much faster. :+1: 

### What does it mean to business?

The benefit is pretty clear -- less resources needed to perform the same amount of jobs. In addition to higher throughput, Crystal processes have significantly smaller RAM footprint. So a business can save big money on computing hardware. :moneybag: 

### Bad news

However, looks like Mike is not going to support the Sidekiq Crystal port anymore ([comment link](https://github.com/mperham/sidekiq.cr/issues/74#issuecomment-439722231)):

> I have no plans to work on Sidekiq.cr in the future. I’m dedicated to Faktory and Faktory Pro which will have cron job support and could support Crystal if someone wants to work on a Faktory worker library in Crystal.

Using Faktory for your business is another topic covered here: *insert link*. For the sake of this post, I'll assume you're convinced that having a separate-processes all-controlled and easily-changeable solution is better. Let's imagine that [sidekiq.cr](https://github.com/mperham/sidekiq.cr) is in active development, and I'll compare [`Onyx::Background`](https://github.com/onyxframework/background) like if Pro and Ent Sidekiq version ports were completed and ready-to-use in Crystal.

# Let the battle begin! :crossed_swords: 

## Licensing

We will start with a important topic for every business -- software licensing.

### Open-source licensing

Both competitors have open-sourced versions with limited functionality.

Sidekiq | Onyx::Background
--- | ---
[LGPLv3](https://github.com/mperham/sidekiq/blob/master/LICENSE) | [BSD-3-Clause](https://github.com/onyxframework/background/blob/master/LICENSE)

:no_entry_sign: Sidekiq's license restricts having private changes, forcing all the modifications to be open-sourced as well. Mike explicitly states in his [comment](https://www.indiehackers.com/forum/-KVv1n8ahAZz0tbWfgxM?commentId=-KXD5DMpanZBTPNdkF8D) on IndieHackers post:

> ... The LGPL prevents anyone else from making closed-source extensions to Sidekiq.

:white_check_mark: In case of Onyx::Background, you can modify the code as you want, keep the changes closed-sourced and sell them without limitations.

### Commercial licensing

Comparable | Sidekiq | Onyx::Background
--- | --- | ---
Pro license limits | None | None
Enterprise license limits | [Workers number](https://github.com/mperham/sidekiq/wiki/Commercial-FAQ#how-does-enterprise-licensing-work) | None
Data collection | Yes (see section 6 of [FAQ](https://billing.contribsys.com/sent/new.cgi)) | No
Access to the code                             | Via private gem server | Via GitHub organization
Communication                              | E-mails | GitHub organization, Slack
Yearly price for Pro license                   | $950                   | $1000
Yearly price for Enterprise license            | From $1,933 to $12,530 | $5,000
Unlimited Enterprise license price             | $60,0000               | $5,000
Other software included with license           | No                     | All components of [@onyxframework](https://github.com/onyxframework)

:no_entry_sign: Sidekiq's Enterprise license restricts the amount of active workers:

> it will not stop but you will get a polite email if you go over your licensed thread count consistently.

and both licenses use rusty private gem server approach. In case of Enterprise, you'll have to pay lots of money for a limited workers amount which consume much more server resources.

:white_check_mark: Onyx::Background licenses have neither limits on usage nor data collection enabled. The collaboration happens with private GitHub teams membership at the [@onyxframework](https://github.com/onyxframework) organization, which includes traditional GitHub approach with PRs and issues; or at the private Slack server.

## Features

In this section I'll compare features of both projects. Please keep in mind that the implementations are different by nature. See the `Onyx::Background` [architecture overview page](https://github.com/onyxframework/background/wiki/Architecture).

### Open-source features

Comparable | Sidekiq | Onyx::Background
--- | --- | ---
Delayed jobs | Yes | Yes
Rescue job errors | Yes | Yes
Self-hosted Web UI | Yes | *TBD*
CLI | No | Yes
Middleware | Yes | N/A\*
Reliable job pulling | [Pro only](https://github.com/mperham/sidekiq/wiki/Reliability#using-super_fetch) | Yes\**
Handling stale jobs | [Pro only](https://github.com/mperham/sidekiq/wiki/Reliability#recovering-jobs) | Yes
Reliable scheduler | [Pro only](https://github.com/mperham/sidekiq/wiki/Reliability#scheduler) | Yes\**

\*There is currently no concept of middleware in Onyx::Background. \**Most of `Onyx::Background` Redis operations are reliable by default.

### Pro features

Comparable | Sidekiq | Onyx::Background
--- | --- | ---
Batches | [Yes](https://github.com/mperham/sidekiq/wiki/Batches) | Yes\*
Reliable job pulling | [Yes](https://github.com/mperham/sidekiq/wiki/Reliability#using-super_fetch) | Yes
Handling stale jobs | [Yes](https://github.com/mperham/sidekiq/wiki/Reliability#recovering-jobs) | Yes
Reliable scheduler | [Yes](https://github.com/mperham/sidekiq/wiki/Reliability#scheduler) | Yes
Self-hosted Web UI | [Yes](https://github.com/mperham/sidekiq/wiki/Pro-Web-UI) | Yes
Expiring jobs | [Yes](https://github.com/mperham/sidekiq/wiki/Pro-Expiring-Jobs) | *TBD*
Statsd metrics| [Yes](https://github.com/mperham/sidekiq/wiki/Pro-Metrics) | *TBD*
Onyx Dashboard integration | No | Yes
CRON jobs | [Enterprise only](https://github.com/mperham/sidekiq/wiki/Ent-Periodic-Jobs) | Yes
Configurable jobs concurrency | [Enterprise only](https://github.com/mperham/sidekiq/wiki/Ent-Rate-Limiting) | Yes\**
Rate limiting | [Enterprise only](https://github.com/mperham/sidekiq/wiki/Ent-Rate-Limiting) | Yes\**
Rolling restarts | [Enterprise only](https://github.com/mperham/sidekiq/wiki/Ent-Rolling-Restarts) | Yes\***

\*Batching is implemented differently in `Onyx::Background`. It's achieved with `Onyx::Background::Manager#wait(job_uuids)` call (*insert docs link here*). \**In `Onyx::Background` concurrency and rate limiting is achieved with job tags (*insert docs link here*). \***In `Onyx::Background` jobs use checkpoints approach.

:white_check_mark: In addition to the `Onyx::Background` Pro features, the licensee gets an access to **all** other [@onyxframework](https://github.com/onyxframework) components Pro versions, most of them integrated with the Onyx Dashboard.

### Enterprise features

Comparable | Sidekiq | Onyx::Background
--- | --- | ---
Redis encryption | [Yes](https://github.com/mperham/sidekiq/wiki/Ent-Encryption) | Yes
Self-hosted Web UI authorization | [Yes](https://github.com/mperham/sidekiq/wiki/Ent-Web-UI) | Yes
Reliable multi-threading | [Yes](https://github.com/mperham/sidekiq/wiki/Ent-Multi-Process) | Yes
Protobuf / MessagePack jobs | No | Yes

:white_check_mark: In addition to the `Onyx::Background` Enterprise features, the licensee gets an access to **all** other [@onyxframework](https://github.com/onyxframework) components Enterprise versions and the Onyx Dashboard source code.

## Conslusion

Finally, it's up to you to decide what fits better for your business. Also consider alternative Crystal background processing projects:

* [dispatch](https://github.com/bmulvihill/dispatch)
* [mosquito](https://github.com/robacarp/mosquito/)