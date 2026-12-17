# LnurlPay SSRF guard: IPv6 forms that embed an IPv4 address, and reserved IPv6 ranges

| Field | Value |
| ---- | ---- |
| Status | Done (2026-12-17) — implemented, tested and documented on `fix/lnurlpay-ipv6-embedded-ipv4`; no release (see §3, D9) |
| Branch | `fix/lnurlpay-ipv6-embedded-ipv4` |
| Owner | Igor / Claude Code Opus 5.5 |
| Created | 2026-12-17 |
| Last update | 2026-12-17 |

## 1. Goal

An external report says that `TLnurlPay.IsPublicIp` (used by `CheckUrlIsSafe` when `BlockPrivateHosts` is on, the default) accepts IPv6 addresses that carry a private IPv4 address inside them (6to4, Teredo, IPv4-translated, local-use NAT64) and several reserved IPv6 ranges. The maintainer asked whether the report is right, measured against the official specifications, and to fix it following the official documents: where the report contradicts them, the official documents win; rules the report adds beyond them are kept only when they are valid, and are marked as decisions of this plan.

Verdict: the report is correct in every factual claim that was checked. Practical risk is low, but it is the class of bug the guard exists to stop and it broke the promise of the unit header.

## 2. Verified context

### 2.1 What the LNURL specifications say

The LUDs (LUD-06 payRequest, LUD-12 comments, LUD-16 Lightning Address) define the HTTP flow and require https (or onion) URLs; they do not define which IP addresses a client may contact. The SSRF guard is a library choice, not a protocol requirement, so the reference for "which addresses are public" is the IETF/IANA: the "Globally Reachable" column of the IANA IPv4 and IPv6 Special-Purpose Address Registries, and the RFCs they cite.

### 2.2 Code before the fix (version 0.0.7)

- `Api/Bitcoin/IdeaL.Lib.Api.Bitcoin.LnurlPay.pas:33-40` (header): promised refusal of "documentation and reserved ranges ... including IPv4-mapped and NAT64 IPv6 forms".
- `IsPublicIPv6` refused `::/96`, `fc00::/7`, `fe80::/10`, `fec0::/10`, `ff00::/8`, `2001:db8::/32`, `100::/64`; it judged the embedded IPv4 only for `::ffff:0:0/96` and `64:ff9b::/96`. Everything else returned `True`.
- `CheckUrlIsSafe` applies `IsPublicIp` to a literal IP host and to every address the resolver returns, so an attacker-controlled AAAA record is enough to reach this code.

### 2.3 IANA IPv6 Special-Purpose Address Registry (read 2026-12-17, registry dated 2025-10-09)

| Block | Name / RFC | Globally reachable | Before | After |
| ---- | ---- | ---- | ---- | ---- |
| `::ffff:0:0/96` | IPv4-mapped, RFC 4291 | False | embedded IPv4 judged | unchanged |
| `64:ff9b::/96` | NAT64 well-known prefix, RFC 6052 | True | embedded IPv4 judged | unchanged (RFC 6052 §3.1: the WKP must not carry non-global IPv4) |
| `64:ff9b:1::/48` | Local-use translation, RFC 8215 | False | accepted | refused |
| `100::/64` | Discard-only, RFC 6666 | False | refused | unchanged |
| `100:0:0:1::/64` | Dummy IPv6 prefix, RFC 9780 | False | accepted | refused |
| `2001::/23` | IETF protocol assignments, RFC 2928 | False, "unless allowed by a more specific allocation" | accepted | refused, except the True blocks below |
| `2001::/32` | Teredo, RFC 4380 | N/A (inside the False `/23`, no True allocation) | accepted | refused |
| `2001:2::/48` | Benchmarking, RFC 5180 | False | accepted | refused |
| `2001:10::/28` | ORCHID (deprecated), RFC 4843 | — (inside the False `/23`) | accepted | refused |
| `2001:1::1/128`, `2001:1::2/128`, `2001:1::3/128` | PCP, TURN, DNS-SD SRP anycast | True | accepted | accepted |
| `2001:3::/32`, `2001:4:112::/48`, `2001:20::/28`, `2001:30::/28` | AMT, AS112-v6, ORCHIDv2, drone DETs | True | accepted | accepted |
| `2002::/16` | 6to4, RFC 3056 | N/A, "see RFC 3056" | accepted | embedded IPv4 judged (RFC 3056 §2: it must be a global IPv4) |
| `3fff::/20` | Documentation, RFC 9637 | False | accepted | refused |
| `5f00::/16` | SRv6 SIDs, RFC 9602 | False | accepted | refused |

IPv4 registry (same date): `192.0.0.9/32` (PCP anycast, RFC 7723) and `192.0.0.10/32` (TURN anycast, RFC 8155) are globally reachable, but `IsPublicIPv4` refused all of `192.0.0.0/24`. Aligned with the registry in the same change, for the same reason as the `2001::/23` exceptions. `192.88.99.0/24` (6to4 relay anycast) is deprecated with a blank "Globally Reachable" cell; not added (§3, D7).

Address layouts checked against the RFCs: 6to4 carries the IPv4 in bits 16..47 (bytes 2..5, RFC 3056 §2); Teredo carries the server IPv4 in bits 32..63 and the client IPv4 XOR `FFFFFFFF` in bits 96..127 (RFC 4380 §4); the IPv4-translated form `::ffff:0:a.b.c.d` (RFC 2765 §2.1) carries it in bytes 12..15.

### 2.4 Reproduction (scratch folder outside the repository)

A console program called `TLnurlPay.TryParseIp` and `TLnurlPay.IsPublicIp` on the 47 addresses of the report.

- Unmodified unit, `dcc64`: 20 of 47 wrong, exactly the 20 addresses listed in the report.
- Unit with the report's patch: 0 wrong on `dcc32`, `dcc64` and FPC 3.2.2 i386-win32.

### 2.5 Practical impact

An address of these forms reaches a private IPv4 host only if the machine running the library has a 6to4 or Teredo interface, or a NAT64/SIIT translator on its path accepts that prefix. On a typical server this is not the case, so the practical risk is low. It still matters because the header promised the opposite, the guard is meant to be independent of the host's network setup, and IPv6-only networks with NAT64 are increasingly common.

## 3. Design decisions

Source of each decision: **official** (follows the IANA registry or an RFC), **report** (adopted from the report and checked against the official documents), **plan** (decided here, beyond both).

- D1 (official): the reference for "public" is the "Globally Reachable" column of the IANA registries. Header, XMLDoc of `IsPublicIp` and `Api/Bitcoin/README.md` now say so.
- D2 (official, contradicts the report): `2001::/23` is refused except the blocks IANA lists as globally reachable (PCP/TURN/DNS-SD anycast, AMT, AS112-v6, ORCHIDv2, DETs). The report refused the whole `/23` and wrote "no public HTTPS host lives here"; the registry says otherwise. New helper `IsGlobalIetfAssignment`.
- D3 (official, same reason as D2): `192.0.0.9` and `192.0.0.10` are accepted in `IsPublicIPv4`.
- D4 (official): 6to4 judged by its embedded IPv4 (RFC 3056 requires a global IPv4 there); Teredo refused (inside the False `/23`); local-use NAT64 refused (RFC 8215 lets each network place the IPv4, so it cannot be judged); `3fff::/20`, `5f00::/16`, `100:0:0:1::/64` refused (False in the registry). `100::/63` covers the discard and the dummy prefix with one rule.
- D5 (report, plan decision): `::ffff:0:0:0/96` IPv4-translated judged by its embedded IPv4. Not in the IANA registry: it exists only in RFC 2765 §2.1 and was dropped by RFC 6145 (the report cited RFC 7915, which does not define it). Kept as hardening because it can carry a private IPv4 and it lies in `::/8`, space reserved by the IETF; the comment in the code points to this plan.
- D6 (report): helper `V4Of` and the one-function layout of the report's patch, adapted to D2-D5.
- D7 (maintainer): no rule for `192.88.99.0/24`. The solution stays generic (driven by the registry); a specific deprecated block with no "Globally Reachable" value is left to callers.
- D8 (official limitation): a network-specific NAT64 prefix (RFC 6052) cannot be known by the library; documented in the header and the README with the firewall advice, as for DNS rebinding.
- D9 (maintainer): no release and no `boss.json` change on Bitbucket; the GitHub mirror has its own release numbering (already at 0.0.8) and is updated later by the maintainer.
- D10 (maintainer): automated tests stay in the existing `Tests/` folder (not a new folder under `Demos/`); AGENTS.md §12 now allows agents to create unit and harmless tests whenever needed.

## 4. Steps

1. Branch `fix/lnurlpay-ipv6-embedded-ipv4` from `origin/master` (`a5d52af`, fetched 2026-12-17). Done.
2. `IdeaL.Lib.Api.Bitcoin.LnurlPay.pas`: header, XMLDoc of `IsPublicIp`, `IsPublicIPv4` (D3), `V4Of`, `IsGlobalIetfAssignment`, `IsPublicIPv6` (D2, D4, D5). ASCII and CRLF kept. Done.
3. Tests (§5). Done.
4. `Api/Bitcoin/README.md`, `AGENTS.md` §10 and §12, `docs/agents/INDEX.md` (`Tests/` note), `docs/agents/CHANGELOG.md`, this plan. Done.
5. Demo: no visible feature, nothing to show.
6. Commit, push to Bitbucket, pull request, merge, delete the remote branch, prune and fetch (asked by the maintainer for this change).

## 5. Test plan

- `Tests/Delphi/Test.IdeaL.Lib.Api.Bitcoin.LnurlPay.pas`, `IsPublicIp_Table`: 43 new cases (IPv4 anycast exceptions, embedded IPv4 forms, `2001::/23` with its globally reachable blocks and their boundaries, `3fff::/20`, `5f00::/16`, `100::/63` with boundaries, and public resolvers as guards against over-blocking).
- `CheckUrlIsSafe_Rules`: literal `https://[2002:7f00:1::]/...` refused. `CheckUrlIsSafe_UsesResolver`: resolver answers `2002:7f00:1::` and `64:ff9b:1::a00:1` refused. No network.
- `Tests/FPC/TestIdeaLLibFpc.pas`: `IpTable` arrays extended with the same addresses; `CheckUrlIsSafe` refuses the 6to4 literal.
- Results 2026-12-17: DUnitX (Win64) 199/199 passed (156 before); fpcunit (FPC 3.2.2 i386-win32) 45/45 passed, `IpTable` and `CheckUrlIsSafe` included; the unit compiles with `dcc32`.

## 6. Risks and limitations

- Behaviour change visible to callers: addresses in the refused ranges, accepted until now, raise `ELnurlPayError`; `192.0.0.9`, `192.0.0.10` and the globally reachable `2001::/23` blocks, refused until now, are accepted. No legitimate LNURL server is expected in any of them.
- A network-specific NAT64 prefix and DNS rebinding remain outside the library's reach (firewall).
- Not covered: IPv6 zone ids and non-canonical IPv4 literals (`0x7f000001`, `127.1`) are not parsed by `TryParseIp`; they go to the resolver and the resolved addresses are checked.
- FPC Unix branch and Lazarus are not compiled on this machine; the change is in code shared by all branches and was compiled with FPC Windows only.

## 7. Open questions for the maintainer

None. Answered on 2026-12-17: 6to4 judged by its embedded IPv4; no `192.88.99.0/24` rule; no release on Bitbucket.

## 8. Progress log

- 2026-12-17: report analysed; claims checked against the code, the RFCs and the IANA registries; failure reproduced (20/47) and the report's patch validated in a scratch folder.
- 2026-12-17: maintainer's answers received; implemented with D2/D3 following the registry instead of the report; DUnitX 199/199, fpcunit 45/45, dcc32 compiles.
