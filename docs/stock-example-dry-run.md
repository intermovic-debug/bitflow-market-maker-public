# First dry-run ticks on Windows

Source a447820d9a484768650f65116fc4d59f0912b7a5. Windows x64, PowerShell 7, Node 26.13.0, npm 11.20.0. Observations from December 4, 2026 UTC.

| Observation | UTC | Detail |
| --- | --- | --- |
| Clone | 03:39:38–03:39:40 | Fresh checkout |
| Install | 03:39:53–03:39:59 | npm ci --ignore-scripts, 124 packages |
| First sBTC tick | 03:40:14–03:40:18 | Checked-in example copied, exit 0 |
| First STX tick | 03:40:18–03:40:22 | Checked-in example copied, exit 0 |
| Direct example sBTC | 03:41:30–03:41:34 | README command, exit 0 |
| Direct example STX | 03:41:34–03:41:39 | README command, exit 0 |

Clone through the first two ticks took 44.4 seconds, including time to read the setup instructions. Both sets of ticks kept **EXECUTION_MODE=dry_run** with an empty signing key and address. All four ticks logged **dry_run: plan logged, no transactions sent**. The test used the default public feeds.

The existing setup leads readers through the funded-wallet prerequisites before it shows the tick command. For the two default profiles, the CLI can read the blank-signer, dry-run examples directly. On the rerun, the logged env files were **.env.sbtc.example** and **.env.stx.example**, and both profile names were preserved. The README now shows these exact commands before the live prerequisites.

Selected output from the direct-example rerun, with only the local checkout path replaced:

~~~text
[03:41:32.710] INFO: [index] starting environment="dev" mode="dry_run" pool="SM1FKXGNZJWSTWDWXQZJNF7B5TV5ZB235JTCXYXKD.dlmm-pool-sbtc-usdcx-v-1-bps-10" strategy="sbtc-usdcx-curve" profile="sbtc" env_file="<repo>\.env.sbtc.example" signer="unset"
[03:41:34.521] INFO: [mm] DECISION=rebalance type=reposition reposition: initial deploy (no liquidity); rebuild curve on active bin 266
[03:41:34.521] INFO: [mm] dry_run: plan logged, no transactions sent
[03:41:34.521] INFO: [mm] tick_end id=1 decision="rebalance" duration="0.42s"

[03:41:37.139] INFO: [index] starting environment="dev" mode="dry_run" pool="SM1FKXGNZJWSTWDWXQZJNF7B5TV5ZB235JTCXYXKD.dlmm-pool-stx-usdcx-v-1-bps-10" strategy="stx-usdcx-curve" profile="stx" env_file="<repo>\.env.stx.example" signer="unset"
[03:41:39.150] INFO: [mm] DECISION=rebalance type=reposition reposition: initial deploy (no liquidity); rebuild curve on active bin 344
[03:41:39.151] INFO: [mm] dry_run: plan logged, no transactions sent
[03:41:39.151] INFO: [mm] tick_end id=1 decision="rebalance" duration="0.61s"
~~~

Typecheck and build passed on Windows. The Windows full suite on the upstream checkout reported 228 passes and two failures in its existing POSIX file-mode assertions. [Upstream PR #38](https://github.com/BitflowFinance/bitflow-market-maker-public/pull/38) tracks those failures.
