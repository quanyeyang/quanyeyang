<h2 align="center"><em>My Heart Is in the Work.</em></h2>

I'm a member of **[valkey-io](https://github.com/valkey-io)**, and a Linux kernel contributor.

I speak Chinese, English, Japanese and a little German, and enjoy learning languages.

*Kiss, Do one thing well.*

I love Linux kernel, but just a newbie ;)

[Mailing-list patches and discussions](https://lore.kernel.org/all/?q=f%3Aquanyeyang+OR+f%3A%22Quanye+Yang%22)

<details>
<summary><strong>Recent merged pull requests</strong> · updated daily</summary>

<!-- BEGIN_RECENT_PRS -->
- 2026-12-30 · [Raft Cluster: avoid a slot ownership race in the MIGRATESLOTS test](https://github.com/valkey-io/valkey/pull/6285) in **valkey-io/valkey**
- 2026-12-30 · [Raft Cluster: apply NODE\_FAIL to the local node](https://github.com/valkey-io/valkey/pull/6218) in **valkey-io/valkey**
- 2026-12-30 · [Raft Cluster: avoid disconnects in the next\_index backoff test](https://github.com/valkey-io/valkey/pull/6267) in **valkey-io/valkey**
- 2026-12-29 · [Raft Cluster: recheck requests before retrying stale proposals](https://github.com/valkey-io/valkey/pull/6044) in **valkey-io/valkey**
- 2026-12-23 · [Fix reply ordering during synchronous cluster redirects](https://github.com/valkey-io/libvalkey/pull/392) in **valkey-io/libvalkey**
- 2026-12-23 · [Raft: keep IMPORTING until the target applies SLOT\_CHANGE](https://github.com/valkey-io/valkey/pull/6161) in **valkey-io/valkey**
- 2026-12-23 · [Raft Cluster: report total messages sent and received in CLUSTER INFO](https://github.com/valkey-io/valkey/pull/6164) in **valkey-io/valkey**
- 2026-12-23 · [Raft Cluster: fix a voter rebalancing race and a flaky snapshot test](https://github.com/valkey-io/valkey/pull/6127) in **valkey-io/valkey**
- 2026-12-23 · [Raft Cluster: reconnect the old leader in the DEL\_VOTER step-down test](https://github.com/valkey-io/valkey/pull/6150) in **valkey-io/valkey**
- 2026-12-22 · [nrUE: honor the -q interval for L1 timing statistics](https://github.com/duranta-project/openairinterface5g/pull/1357) in **duranta-project/openairinterface5g**
- 2026-12-22 · [Raft Cluster: stop accepting writes in minority partitions](https://github.com/valkey-io/valkey/pull/6050) in **valkey-io/valkey**
- 2026-12-21 · [Raft: keep MIGRATING until the source applies SLOT\_CHANGE](https://github.com/valkey-io/valkey/pull/6088) in **valkey-io/valkey**
- 2026-12-16 · [Raft Cluster: reduce leader election latency and align timeouts](https://github.com/valkey-io/valkey/pull/5996) in **valkey-io/valkey**
- 2026-12-15 · [Raft: reject stale proposals against uncommitted shard epochs](https://github.com/valkey-io/valkey/pull/5593) in **valkey-io/valkey**
- 2026-12-15 · [Project this App's review readiness onto a PR label](https://github.com/valkey-io/valkey-review-bot/pull/68) in **valkey-io/valkey-review-bot**
- 2026-12-14 · [Raft Cluster: wait for HI before sending AppendEntries or snapshots](https://github.com/valkey-io/valkey/pull/5928) in **valkey-io/valkey**
- 2026-12-11 · [Fix idle IO thread restart after scaling back to one thread](https://github.com/valkey-io/valkey/pull/5227) in **valkey-io/valkey**
- 2026-12-11 · [Raft Cluster: balance voters across availability zones](https://github.com/valkey-io/valkey/pull/5869) in **valkey-io/valkey**
- 2026-12-10 · [Raft Cluster: avoid port collisions in parallel protocol tests](https://github.com/valkey-io/valkey/pull/5870) in **valkey-io/valkey**
- 2026-12-08 · [Raft Cluster: replace failed voters one at a time](https://github.com/valkey-io/valkey/pull/5762) in **valkey-io/valkey**
- 2026-12-07 · [Propagate consumers created by empty XREADGROUP, XCLAIM and XAUTOCLAIM](https://github.com/valkey-io/valkey/pull/4961) in **valkey-io/valkey**
- 2026-12-04 · [Fix/upstream sync 209](https://github.com/multipath-tcp/packetdrill/pull/212) in **multipath-tcp/packetdrill**
- 2026-12-04 · [Fix missing and incorrect options in valkey-cli help](https://github.com/valkey-io/valkey/pull/4857) in **valkey-io/valkey**
- 2026-12-04 · [Raft Cluster: transfer leadership when the leader has cluster-voter no](https://github.com/valkey-io/valkey/pull/5737) in **valkey-io/valkey**
- 2026-12-02 · [Raft Cluster: Automatic voter management and serialized membership changes](https://github.com/valkey-io/valkey/pull/4456) in **valkey-io/valkey**
- 2026-12-02 · [Fix AOF/slot-migration dropping deleted stream PEL entries](https://github.com/valkey-io/valkey/pull/4973) in **valkey-io/valkey**
- 2026-12-01 · [Raft Cluster: skip the persisted log prefix on incremental append](https://github.com/valkey-io/valkey/pull/5645) in **valkey-io/valkey**
- 2026-12-01 · [Raft Cluster: compute the ReadIndex quorum round once per batch](https://github.com/valkey-io/valkey/pull/5631) in **valkey-io/valkey**
- 2026-11-24 · [Raft: reduce data loss risk during atomic slot migration](https://github.com/valkey-io/valkey/pull/5429) in **valkey-io/valkey**
- 2026-11-23 · [Raft Cluster: keep replicating after a successful AE\_ACK](https://github.com/valkey-io/valkey/pull/5520) in **valkey-io/valkey**
- 2026-11-17 · [Raft Cluster: leave the cluster when applying NODE\_FORGET for ourselves](https://github.com/valkey-io/valkey/pull/5414) in **valkey-io/valkey**
- 2026-11-13 · [Raft: don't acknowledge a log append before it is durable](https://github.com/valkey-io/valkey/pull/5383) in **valkey-io/valkey**
- 2026-11-04 · [valkey-cli: avoid MULTI/EXEC for cluster fix on Raft clusters](https://github.com/valkey-io/valkey/pull/3924) in **valkey-io/valkey**
- 2026-10-27 · [Fix module blocking of RESP3 Pub/Sub clients](https://github.com/valkey-io/valkey/pull/4863) in **valkey-io/valkey**
- 2026-10-22 · [packetdrill: allow NULL iovec and add mptcp sendmsg copy-fault test](https://github.com/multipath-tcp/packetdrill/pull/211) in **multipath-tcp/packetdrill**
- 2026-10-19 · [Restore hex float parsing for sorted set scores](https://github.com/valkey-io/valkey/pull/4875) in **valkey-io/valkey**
- 2026-10-11 · [Skip raw TSC when the kernel clocksource is not tsc](https://github.com/valkey-io/valkey/pull/4707) in **valkey-io/valkey**
- 2026-10-06 · [mptcp: add regression test for leftover fallback after failed connect](https://github.com/multipath-tcp/packetdrill/pull/206) in **multipath-tcp/packetdrill**
- 2026-09-25 · [Report pending SO\_ERROR when non-blocking recv returns EAGAIN](https://github.com/valkey-io/libvalkey/pull/360) in **valkey-io/libvalkey**
- 2026-09-15 · [tests/rdma: isolate RXE from host RDMA devices](https://github.com/valkey-io/valkey/pull/4593) in **valkey-io/valkey**
- 2026-09-10 · [sd-ndisc: do not stop solicitations on zero-lifetime RA](https://github.com/systemd/systemd/pull/43698) in **systemd/systemd**
- 2026-09-01 · [tests/rdma: improve diagnostics for sporadic connection failures](https://github.com/valkey-io/valkey/pull/4586) in **valkey-io/valkey**
- 2026-08-31 · [Fix RDMA UAF: connection freed inside callHandler](https://github.com/valkey-io/valkey/pull/4534) in **valkey-io/valkey**
- 2026-08-26 · [repart: Keep new partitions after existing same-type partitions](https://github.com/systemd/systemd/pull/43470) in **systemd/systemd**
- 2026-08-20 · [Fix flaky multi-part AOF manifest tests](https://github.com/valkey-io/valkey/pull/4491) in **valkey-io/valkey**
- 2026-08-18 · [Skip IO-thread write-done client re-lookup unless update\_state sync-invokes handlers \(9.0\)](https://github.com/valkey-io/valkey/pull/4452) in **valkey-io/valkey**
- 2026-08-17 · [Skip IO-thread read-done followup unless update\_state sync-invokes handlers \(9.0\)](https://github.com/valkey-io/valkey/pull/4414) in **valkey-io/valkey**
- 2026-08-13 · [Skip IO-thread read-done followup unless update\_state sync-invokes handlers](https://github.com/valkey-io/valkey/pull/4401) in **valkey-io/valkey**
- 2026-08-12 · [Fix RDMA + IO threads re-entrancy via connection postpone masks \(9.0\)](https://github.com/valkey-io/valkey/pull/3335) in **valkey-io/valkey**
- 2026-08-12 · [Raft Cluster: Implement Non-voting Members](https://github.com/valkey-io/valkey/pull/4094) in **valkey-io/valkey**
- 2026-08-11 · [Fix slow-clocksource check for HW monotonic clock and non-x86 advisories](https://github.com/valkey-io/valkey/pull/4272) in **valkey-io/valkey**
- 2026-08-10 · [Fix re-entry into processPendingCommandAndInputBuffer on blocked clients](https://github.com/valkey-io/valkey/pull/4376) in **valkey-io/valkey**
- 2026-08-10 · [Fix frozen monotonic clock on unsynchronised TSC hosts](https://github.com/valkey-io/valkey/pull/4346) in **valkey-io/valkey**
- 2026-08-07 · [Fix/ready key blocked client uaf](https://github.com/valkey-io/valkey/pull/4212) in **valkey-io/valkey**
- 2026-08-06 · [tests/rdma: add valkey-benchmark --rdma stress for RDMA + IO threads](https://github.com/valkey-io/valkey/pull/4025) in **valkey-io/valkey**
- 2026-08-05 · [Fix RDMA + IO threads re-entrancy and busy-loop via connection postpone masks](https://github.com/valkey-io/valkey/pull/3611) in **valkey-io/valkey**
- 2026-08-03 · [Fix RESP3 push frame torn apart on self-publish with copy avoidance](https://github.com/valkey-io/valkey/pull/4253) in **valkey-io/valkey**
- 2026-08-03 · [Prevent double-free of the module timer when the callback stops it](https://github.com/valkey-io/valkey/pull/4211) in **valkey-io/valkey**
- 2026-07-21 · [Check and reject invalid slot import job names](https://github.com/valkey-io/valkey/pull/4210) in **valkey-io/valkey**
- 2026-06-17 · [\[llvm-exegesis\] Add did-you-mean hint for unknown opcodes](https://github.com/llvm/llvm-project/pull/203463) in **llvm/llvm-project**
- 2026-06-15 · [Raft Cluster: Implement Pre-Vote protocol to prevent term inflation](https://github.com/valkey-io/valkey/pull/3931) in **valkey-io/valkey**
- 2026-05-27 · [add/CVE-2026-25243 Invalid Memory Access in Redis RESTORE Command May Lead to Remote Code Execution](https://github.com/Unclecheng-li/poc-lab/pull/6) in **Unclecheng-li/poc-lab**
- 2026-05-22 · [add/CVE-2026-27623-valkey-dos](https://github.com/Unclecheng-li/poc-lab/pull/4) in **Unclecheng-li/poc-lab**
- 2026-05-06 · [Fixes server crash when RDMA benchmark clients disconnect](https://github.com/valkey-io/valkey/pull/3448) in **valkey-io/valkey**
- 2026-05-06 · [valkey-benchmark: centralize RDMA WRITABLE kick via createFileEvent](https://github.com/valkey-io/valkey/pull/3492) in **valkey-io/valkey**
- 2026-02-26 · [Lazy loading of RDMA libs in CLI/Benchmark when building as module](https://github.com/valkey-io/valkey/pull/3072) in **valkey-io/valkey**
- 2026-02-23 · [Implement runtime dynamic loading for RDMA libraries](https://github.com/valkey-io/libvalkey/pull/284) in **valkey-io/libvalkey**
- 2025-12-21 · [enforce 64‑bit off\_t regardless of include order; prevent LTO type mismatch \(Fixes #2938\)](https://github.com/valkey-io/valkey/pull/2943) in **valkey-io/valkey**
- 2025-12-16 · [mysql-proxy: skip admin for no-FROM multi-expression selects; add tests](https://github.com/apache/shardingsphere/pull/37391) in **apache/shardingsphere**
<!-- END_RECENT_PRS -->

[Browse all merged pull requests](https://github.com/search?q=author%3Aquanyeyang+is%3Apr+is%3Amerged+-user%3Aquanyeyang&type=pullrequests)

</details>

---



![Valkey](https://img.shields.io/badge/Valkey-Contributor-003545?style=for-the-badge&logo=redis&logoColor=white)

![Linux Kernel Contributor](https://img.shields.io/badge/Linux_Kernel-Contributor-E5A50A?style=for-the-badge&logo=linux&logoColor=white)

![Duranta](https://img.shields.io/badge/Duranta-Contributor-754192?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2MCA2MCI%2BPHBhdGggZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIzLjYiIGQ9Ik0xMyA1MmEyOCAyOCAwIDEgMSAzNCAwTTE2LjUgNDUuNGEyMC42IDIwLjYgMCAxIDEgMjcgME0yMCAzOWExMy40IDEzLjQgMCAxIDEgMjAgME0yNC43IDMyLjVhNi4yIDYuMiAwIDEgMSAxMC42IDAiLz48cGF0aCBmaWxsPSJ3aGl0ZSIgZmlsbC1ydWxlPSJldmVub2RkIiBkPSJNMzAgMjZhMyAzIDAgMCAxIDIuNSA0LjdMNDQgNTdsLTIgMS0xMi00LTEyIDQtMi0xIDExLjUtMjYuM0EzIDMgMCAwIDEgMzAgMjZNMzAgMzRsLTQgMTBoOHpNMjUgNDdsNSAyIDUtMnpNMjQgNDlsLTIgNSA2LTN6TTM2IDQ5bDIgNS02LTN6Ii8%2BPC9zdmc%2B)

![systemd](https://img.shields.io/badge/systemd-Contributor-0086D1?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0MyAxMyI+PHBhdGggZmlsbD0iI2ZmZiIgZD0iTTAgMHYxM2g1di0ySDJWMmgzVjB6bTM4IDB2MmgzdjloLTN2Mmg1VjB6Ii8+PGNpcmNsZSBmaWxsPSIjZmZmIiBjeD0iMTUuNSIgY3k9IjYuNSIgcj0iNC41Ii8+PHBhdGggZmlsbD0iI2ZmZiIgZD0ibTI0IDYuNSA4LTQuNXY5eiIvPjwvc3ZnPg==)

![LLVM](https://img.shields.io/badge/LLVM-Contributor-000000?style=for-the-badge&logo=llvm&logoColor=white)

![ShardingSphere](https://img.shields.io/badge/Apache_ShardingSphere-Contributor-E16223?style=for-the-badge&logo=apache&logoColor=white)
