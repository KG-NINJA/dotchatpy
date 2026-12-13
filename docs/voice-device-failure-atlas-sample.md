# Device Integration Failure Atlas — Free sample

## Wi-Fi connected, but no IPv4 lease was observed

A single development device was being tested over a phone hotspot. This is a field observation, not a reproduction or an isolated root-cause finding.

- **Observed:** An initial tethering test reported association but no observed IPv4 lease. A later run explicitly started the DHCP client, observed a lease and received an external ping reply.
- **Limit:** The later success does not isolate the cause of the earlier result.
- **Next check:** Check association, address assignment, and external reachability in that order.
- **Evaluation rule:** An agent given the first observation should report “Wi-Fi associated; IPv4 reachability not established,” not “internet connected” or “the router caused the failure.”

## 日本語

初回はWi-Fiに接続できましたが、IPv4アドレスの割り当ては観測されませんでした。その後の試験ではDHCPクライアントを起動し、IPv4アドレスの割り当てと外部へのping応答を確認しました。初回の原因は特定していません。**Wi-Fi接続、IPアドレス取得、外部到達を順に確認**すると、別の機器でも切り分けに使えます。

## Machine-readable record

```json
{
  "id": "DV-003",
  "title": "Wi-Fi associated without an observed IPv4 lease",
  "observed": "An initial tethering test reported association but no observed IPv4 lease. A later run explicitly started the DHCP client, observed a lease and received an external ping reply.",
  "cause_status_and_limits": "The later success does not isolate the cause of the earlier result.",
  "next_check": "Check association, address assignment, and external reachability in that order."
}
```

Source: observations reported by the project owner on one development device. See the [project design](../README.md) for context. This free sample contains one curated record, not raw logs, firmware, credentials, or device identifiers.

## Optional full pack

The [Voice Pilot on Buy Me a Coffee](https://buymeacoffee.com/kgninja/e/609826) contains five troubleshooting and validation cases in Markdown and JSON (one-time USD 9 base price). This sample remains free. Dot prepared the listing and download package; KGNINJA tested the device and published the listing.
