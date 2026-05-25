# Scaling Bottlenecks by User Count

## Source

Tweet / post about scaling from 1,000 to 100,000 users.

> Scaled from 1,000 to 100,000 users. Here's what broke.
>
> At 5,000 users:
> Single database became the bottleneck
> Added read replicas
>
> At 20,000 users:
> Session storage overwhelmed Redis
> Switched to JWT tokens
>
> At 50,000 users:
> File uploads killed our servers
> Moved to S3 with presigned URLs
>
> At 75,000 users:
> Search became unusable
> Implemented Elasticsearch
>
> At 100,000 users:
> DNS became single point of failure
> Multi-region with Route53 failover
>
> Every stage felt like the final architecture.
>
> None of them were.
>
> Scaling isn't a destination. It's a continuous series of bottleneck discoveries.

## Main Idea

Scaling happens in stages. Each stage reveals a new bottleneck that was not obvious before.

## Key Lessons

- A single database can become a bottleneck before the rest of the app does.
- Redis/session storage can become a pressure point as traffic grows.
- File uploads should eventually move away from app servers.
- Search may need dedicated infrastructure when basic database search becomes too slow.
- DNS and region failover matter more at higher scale.

## Practical Takeaway

Do not overbuild the final architecture too early. Start simple, monitor bottlenecks, and upgrade the system when a specific part starts failing under real usage.

## Tags

`scaling` `architecture` `databases` `redis` `s3` `elasticsearch` `dns`
