# Black Hat Quantum

The full Scripture Armor tool collection — all 267 registry entries — in one palace,
under Ronin authority to modify. Wings are the registry's own categories; every tool
sits in its own room with its files and a PROVENANCE.md card (upstream, HEAD, license).
The palace map is [tool-registry.json](tool-registry.json).

Status: {"ALREADY": 4, "PENDING": 231, "HOUSED-IN-PALACE": 26, "NO-SOURCE": 6, "OBTAIN-PENDING": 2} — 38 of 269 entries in place.

## Application bootstrap

The application this collection serves is bootstrapped under [app/](app/) — spec of record: [app/BOOTSTRAP.md](app/BOOTSTRAP.md). Open JEV routes, Ollama runs local inference, a lightweight chat interface is the front end, and the AI browser works over the Headscale network.

## Wing: armor-stages

- [Ghidra binary analysis](armor-stages/binary-analysis/) — `binary-analysis` — PENDING
- [Sandbox execution pass](armor-stages/execution-pass/) — `execution-pass` — ALREADY
- [Format inspection](armor-stages/format-inspection/) — `format-inspection` — ALREADY
- [REA inspection](armor-stages/rea-inspection/) — `rea-inspection` — ALREADY
- [Source scan](armor-stages/source-scan/) — `source-scan` — ALREADY

## Wing: colosseum-a

- [Caldera](colosseum-a/colosseum-a-001-caldera/) — `colosseum-a-001` — PENDING
- [Atomic Red Team / Invoke-Atomic](colosseum-a/colosseum-a-002-atomic-red-team/) — `colosseum-a-002` — PENDING
- [Mythic](colosseum-a/colosseum-a-003-mythic/) — `colosseum-a-003` — PENDING
- [Sliver](colosseum-a/colosseum-a-004-sliver/) — `colosseum-a-004` — PENDING
- [Ghostwriter](colosseum-a/colosseum-a-005-ghostwriter/) — `colosseum-a-005` — PENDING
- [VECTR](colosseum-a/colosseum-a-006-vectr/) — `colosseum-a-006` — PENDING
- [Infection Monkey](colosseum-a/colosseum-a-007-infection-monkey/) — `colosseum-a-007` — PENDING
- [ATT&CK Navigator (the map — judges, does not fight)](colosseum-a/colosseum-a-008-att-ck-navigator-the-map-judges-does-not-fight/) — `colosseum-a-008` — PENDING

## Wing: colosseum-b

- [PyRIT (microsoft/PyRIT — Azure repo archived)](colosseum-b/colosseum-b-001-pyrit/) — `colosseum-b-001` — PENDING
- [garak](colosseum-b/colosseum-b-002-garak/) — `colosseum-b-002` — PENDING
- [ART (Adversarial Robustness Toolbox)](colosseum-b/colosseum-b-003-art/) — `colosseum-b-003` — PENDING
- [Counterfit](colosseum-b/colosseum-b-004-counterfit/) — `colosseum-b-004` — PENDING

## Wing: colosseum-c

- [BloodHound (+RustHound)](colosseum-c/colosseum-c-001-bloodhound/) — `colosseum-c-001` — PENDING
- [Impacket](colosseum-c/colosseum-c-002-impacket/) — `colosseum-c-002` — PENDING
- [Certipy](colosseum-c/colosseum-c-003-certipy/) — `colosseum-c-003` — PENDING
- [Rubeus](colosseum-c/colosseum-c-004-rubeus/) — `colosseum-c-004` — PENDING
- [KrbRelayUp](colosseum-c/colosseum-c-005-krbrelayup/) — `colosseum-c-005` — PENDING
- [krbrelayx](colosseum-c/colosseum-c-006-krbrelayx/) — `colosseum-c-006` — PENDING
- [ForgeCert](colosseum-c/colosseum-c-007-forgecert/) — `colosseum-c-007` — PENDING
- [PKINITtools](colosseum-c/colosseum-c-008-pkinittools/) — `colosseum-c-008` — HOUSED-IN-PALACE
- [Whisker / pywhisker](colosseum-c/colosseum-c-009-pywhisker/) — `colosseum-c-009` — PENDING

## Wing: colosseum-d

- [mitm6](colosseum-d/colosseum-d-001-mitm6/) — `colosseum-d-001` — PENDING
- [Coercer (PetitPotam / DFSCoerce / ShadowCoerce)](colosseum-d/colosseum-d-002-coercer/) — `colosseum-d-002` — PENDING
- [WebClientServiceScanner](colosseum-d/colosseum-d-003-webclientservicescanner/) — `colosseum-d-003` — HOUSED-IN-PALACE
- [DonPAPI](colosseum-d/colosseum-d-004-donpapi/) — `colosseum-d-004` — PENDING
- [gMSADumper](colosseum-d/colosseum-d-005-gmsadumper/) — `colosseum-d-005` — PENDING
- [LAPSToolkit / pyLAPS](colosseum-d/colosseum-d-006-pylaps/) — `colosseum-d-006` — PENDING
- [PowerUpSQL / MSSQLPwner](colosseum-d/colosseum-d-007-mssqlpwner/) — `colosseum-d-007` — PENDING
- [Snaffler](colosseum-d/colosseum-d-008-snaffler/) — `colosseum-d-008` — PENDING
- [MANSPIDER](colosseum-d/colosseum-d-009-manspider/) — `colosseum-d-009` — HOUSED-IN-PALACE
- [PowerView](colosseum-d/colosseum-d-010-powerview/) — `colosseum-d-010` — PENDING
- [BloodyAD](colosseum-d/colosseum-d-011-bloodyad/) — `colosseum-d-011` — PENDING
- [SharpGPOAbuse / pyGPOAbuse](colosseum-d/colosseum-d-012-pygpoabuse/) — `colosseum-d-012` — PENDING
- [Grouper2](colosseum-d/colosseum-d-013-grouper2/) — `colosseum-d-013` — PENDING
- [SharpSCCM / sccmhunter](colosseum-d/colosseum-d-014-sharpsccm/) — `colosseum-d-014` — PENDING
- [PXEThief](colosseum-d/colosseum-d-015-pxethief/) — `colosseum-d-015` — PENDING
- [SharpStay / PowerLurk](colosseum-d/colosseum-d-016-sharpstay-powerlurk/) — `colosseum-d-016` — PENDING
- [GodPotato](colosseum-d/colosseum-d-017-godpotato/) — `colosseum-d-017` — PENDING
- [JuicyPotatoNG](colosseum-d/colosseum-d-018-juicypotatong/) — `colosseum-d-018` — HOUSED-IN-PALACE
- [PrintSpoofer](colosseum-d/colosseum-d-019-printspoofer/) — `colosseum-d-019` — PENDING
- [PrivescCheck](colosseum-d/colosseum-d-020-privesccheck/) — `colosseum-d-020` — PENDING
- [SharpUp](colosseum-d/colosseum-d-021-sharpup/) — `colosseum-d-021` — PENDING
- [Nanodump](colosseum-d/colosseum-d-022-nanodump/) — `colosseum-d-022` — PENDING
- [pypykatz](colosseum-d/colosseum-d-023-pypykatz/) — `colosseum-d-023` — PENDING
- [lsassy](colosseum-d/colosseum-d-024-lsassy/) — `colosseum-d-024` — PENDING
- [SafetyKatz](colosseum-d/colosseum-d-025-safetykatz/) — `colosseum-d-025` — PENDING
- [Seatbelt](colosseum-d/colosseum-d-026-seatbelt/) — `colosseum-d-026` — PENDING
- [SharpView](colosseum-d/colosseum-d-027-sharpview/) — `colosseum-d-027` — HOUSED-IN-PALACE
- [SysWhispers3](colosseum-d/colosseum-d-028-syswhispers3/) — `colosseum-d-028` — PENDING
- [Invoke-Obfuscation](colosseum-d/colosseum-d-029-invoke-obfuscation/) — `colosseum-d-029` — HOUSED-IN-PALACE
- [Chameleon](colosseum-d/colosseum-d-030-chameleon/) — `colosseum-d-030` — PENDING
- [SharpUnhooker](colosseum-d/colosseum-d-031-sharpunhooker/) — `colosseum-d-031` — PENDING
- [Perun's Fart](colosseum-d/colosseum-d-032-art/) — `colosseum-d-032` — PENDING
- [AMSI.fail](colosseum-d/colosseum-d-033-amsi-fail/) — `colosseum-d-033` — PENDING
- [EtwPatcher](colosseum-d/colosseum-d-034-etwpatcher/) — `colosseum-d-034` — PENDING
- [EDRSandblast](colosseum-d/colosseum-d-035-edrsandblast/) — `colosseum-d-035` — PENDING
- [Backstab](colosseum-d/colosseum-d-036-backstab/) — `colosseum-d-036` — PENDING
- [Terminus](colosseum-d/colosseum-d-037-terminus/) — `colosseum-d-037` — PENDING
- [Spartacus](colosseum-d/colosseum-d-038-art/) — `colosseum-d-038` — PENDING
- [Robber](colosseum-d/colosseum-d-039-robber/) — `colosseum-d-039` — PENDING
- [PipeViewer](colosseum-d/colosseum-d-040-pipeviewer/) — `colosseum-d-040` — PENDING
- [NamedPipeProwler](colosseum-d/colosseum-d-041-prowler/) — `colosseum-d-041` — NO-SOURCE
- [SSH-Snake](colosseum-d/colosseum-d-042-ssh-snake/) — `colosseum-d-042` — PENDING
- [ssh-agent-hijack](colosseum-d/colosseum-d-043-ssh-agent-hijack/) — `colosseum-d-043` — PENDING
- [showmount / nfspy](colosseum-d/colosseum-d-044-showmount/) — `colosseum-d-044` — PENDING

## Wing: colosseum-e

- [ROADtools](colosseum-e/colosseum-e-001-roadtools/) — `colosseum-e-001` — PENDING
- [GraphRunner](colosseum-e/colosseum-e-002-graphrunner/) — `colosseum-e-002` — PENDING
- [AADInternals](colosseum-e/colosseum-e-003-aadinternals/) — `colosseum-e-003` — PENDING
- [TokenTactics](colosseum-e/colosseum-e-004-tokentactics/) — `colosseum-e-004` — HOUSED-IN-PALACE
- [MailSniper](colosseum-e/colosseum-e-005-mailsniper/) — `colosseum-e-005` — PENDING
- [Ruler](colosseum-e/colosseum-e-006-ruler/) — `colosseum-e-006` — PENDING
- [MAAD-AF](colosseum-e/colosseum-e-007-maad-af/) — `colosseum-e-007` — PENDING
- [o365spray](colosseum-e/colosseum-e-008-o365spray/) — `colosseum-e-008` — PENDING
- [MFASweep](colosseum-e/colosseum-e-009-mfasweep/) — `colosseum-e-009` — PENDING
- [SkyArk](colosseum-e/colosseum-e-010-skyark/) — `colosseum-e-010` — HOUSED-IN-PALACE
- [Pacu](colosseum-e/colosseum-e-011-pacu/) — `colosseum-e-011` — PENDING
- [ScoutSuite](colosseum-e/colosseum-e-012-scoutsuite/) — `colosseum-e-012` — PENDING
- [CloudFox](colosseum-e/colosseum-e-013-cloudfox/) — `colosseum-e-013` — PENDING
- [Prowler](colosseum-e/colosseum-e-014-prowler/) — `colosseum-e-014` — PENDING
- [aws_consoler](colosseum-e/colosseum-e-015-aws-consoler/) — `colosseum-e-015` — HOUSED-IN-PALACE
- [CloudEnum](colosseum-e/colosseum-e-016-cloudenum/) — `colosseum-e-016` — PENDING
- [S3Scanner](colosseum-e/colosseum-e-017-s3scanner/) — `colosseum-e-017` — PENDING

## Wing: colosseum-f

- [GraphQLmap / Clairvoyance](colosseum-f/colosseum-f-001-clairvoyance/) — `colosseum-f-001` — PENDING
- [InQL](colosseum-f/colosseum-f-002-inql/) — `colosseum-f-002` — PENDING
- [BatchQL](colosseum-f/colosseum-f-003-batchql/) — `colosseum-f-003` — PENDING
- [GraphQL-Cop](colosseum-f/colosseum-f-004-graphql-cop/) — `colosseum-f-004` — PENDING
- [jwt_tool](colosseum-f/colosseum-f-005-jwt-tool/) — `colosseum-f-005` — PENDING
- [Kiterunner](colosseum-f/colosseum-f-006-kiterunner/) — `colosseum-f-006` — PENDING
- [Arjun](colosseum-f/colosseum-f-007-arjun/) — `colosseum-f-007` — PENDING
- [Commix](colosseum-f/colosseum-f-008-commix/) — `colosseum-f-008` — PENDING
- [LFISuite / Kadimus](colosseum-f/colosseum-f-009-lfisuite-kadimus/) — `colosseum-f-009` — PENDING
- [XSStrike](colosseum-f/colosseum-f-010-xsstrike/) — `colosseum-f-010` — HOUSED-IN-PALACE
- [Autorize](colosseum-f/colosseum-f-011-autorize/) — `colosseum-f-011` — PENDING
- [Turbo Intruder](colosseum-f/colosseum-f-012-turbo-intruder/) — `colosseum-f-012` — PENDING
- [SSTImap / Tplmap](colosseum-f/colosseum-f-013-sstimap/) — `colosseum-f-013` — PENDING
- [NoSQLMap / nosqli](colosseum-f/colosseum-f-014-nosqlmap/) — `colosseum-f-014` — PENDING
- [LDAPFragger](colosseum-f/colosseum-f-015-ldapfragger/) — `colosseum-f-015` — HOUSED-IN-PALACE
- [XXEinjector](colosseum-f/colosseum-f-016-xxeinjector/) — `colosseum-f-016` — PENDING
- [ppfuzz](colosseum-f/colosseum-f-017-ppfuzz/) — `colosseum-f-017` — PENDING
- [Gopherus / SSRFmap](colosseum-f/colosseum-f-018-ssrfmap/) — `colosseum-f-018` — PENDING
- [HTTP Request Smuggler / smuggler.py](colosseum-f/colosseum-f-019-http-request-smuggler/) — `colosseum-f-019` — PENDING
- [SAMLRaider](colosseum-f/colosseum-f-020-samlraider/) — `colosseum-f-020` — PENDING
- [OAuth-Tester / Burp OAuth scanner](colosseum-f/colosseum-f-021-burp-oauth-scanner/) — `colosseum-f-021` — PENDING
- [Corsy / CORScanner](colosseum-f/colosseum-f-022-corsy-corscanner/) — `colosseum-f-022` — PENDING
- [PostMessage-Tracker](colosseum-f/colosseum-f-023-postmessage-tracker/) — `colosseum-f-023` — PENDING
- [git-dumper / GitTools](colosseum-f/colosseum-f-024-git-dumper/) — `colosseum-f-024` — PENDING
- [ds_store_exp](colosseum-f/colosseum-f-025-ds-store-exp/) — `colosseum-f-025` — PENDING
- [Subzy / subjack](colosseum-f/colosseum-f-026-subjack/) — `colosseum-f-026` — PENDING
- [BypassWAF](colosseum-f/colosseum-f-027-bypasswaf/) — `colosseum-f-027` — PENDING
- [wafw00f](colosseum-f/colosseum-f-028-wafw00f/) — `colosseum-f-028` — PENDING
- [ParamMiner](colosseum-f/colosseum-f-029-paramminer/) — `colosseum-f-029` — PENDING
- [Singularity of Origin](colosseum-f/colosseum-f-030-singularity/) — `colosseum-f-030` — PENDING
- [ShadowWorkers](colosseum-f/colosseum-f-031-shadowworkers/) — `colosseum-f-031` — PENDING
- [ysoserial](colosseum-f/colosseum-f-032-ysoserial/) — `colosseum-f-032` — PENDING
- [ysoserial.net](colosseum-f/colosseum-f-033-ysoserial-net/) — `colosseum-f-033` — PENDING
- [phpggc](colosseum-f/colosseum-f-034-phpggc/) — `colosseum-f-034` — PENDING
- [marshalsec](colosseum-f/colosseum-f-035-marshalsec/) — `colosseum-f-035` — PENDING
- [Blacklist3r / ViewGen](colosseum-f/colosseum-f-036-blacklist3r/) — `colosseum-f-036` — PENDING
- [redis-rogue-server / RedisWriteFile](colosseum-f/colosseum-f-037-redis-rogue-server-rediswritefile/) — `colosseum-f-037` — PENDING

## Wing: colosseum-g

- [TruffleHog](colosseum-g/colosseum-g-001-trufflehog/) — `colosseum-g-001` — PENDING
- [Gitleaks](colosseum-g/colosseum-g-002-gitleaks/) — `colosseum-g-002` — PENDING
- [GitRob](colosseum-g/colosseum-g-003-gitrob/) — `colosseum-g-003` — PENDING
- [Confused](colosseum-g/colosseum-g-004-confused/) — `colosseum-g-004` — HOUSED-IN-PALACE

## Wing: colosseum-h

- [Peirates](colosseum-h/colosseum-h-001-peirates/) — `colosseum-h-001` — PENDING
- [CDK](colosseum-h/colosseum-h-002-cdk/) — `colosseum-h-002` — PENDING
- [kube-hunter](colosseum-h/colosseum-h-003-kube-hunter/) — `colosseum-h-003` — HOUSED-IN-PALACE
- [deepce](colosseum-h/colosseum-h-004-deepce/) — `colosseum-h-004` — HOUSED-IN-PALACE
- [CDK-Zero / amicontained](colosseum-h/colosseum-h-005-cdk/) — `colosseum-h-005` — PENDING
- [trivy-operator](colosseum-h/colosseum-h-006-trivy-operator/) — `colosseum-h-006` — PENDING
- [Kubescape](colosseum-h/colosseum-h-007-kubescape/) — `colosseum-h-007` — PENDING
- [ORAS](colosseum-h/colosseum-h-008-oras/) — `colosseum-h-008` — PENDING
- [crane](colosseum-h/colosseum-h-009-crane/) — `colosseum-h-009` — PENDING
- [Gato / Gato-X](colosseum-h/colosseum-h-010-gato-x/) — `colosseum-h-010` — PENDING
- [Pipeline-Goat / Cacheract](colosseum-h/colosseum-h-011-pipeline-goat-cacheract/) — `colosseum-h-011` — PENDING
- [Dependency-Check / OSV-Scanner](colosseum-h/colosseum-h-012-dependency-check/) — `colosseum-h-012` — PENDING
- [Cosign / Rekor (audit mode)](colosseum-h/colosseum-h-013-cosign/) — `colosseum-h-013` — PENDING

## Wing: colosseum-i

- [PEASS-ng](colosseum-i/colosseum-i-001-peass-ng/) — `colosseum-i-001` — PENDING
- [LinEnum](colosseum-i/colosseum-i-002-linenum/) — `colosseum-i-002` — HOUSED-IN-PALACE
- [LSE](colosseum-i/colosseum-i-003-marshalsec/) — `colosseum-i-003` — PENDING
- [pspy](colosseum-i/colosseum-i-004-pspy/) — `colosseum-i-004` — PENDING
- [Traitor](colosseum-i/colosseum-i-005-traitor/) — `colosseum-i-005` — PENDING
- [Sudomy / Sudo_Killer](colosseum-i/colosseum-i-006-sudo-killer/) — `colosseum-i-006` — PENDING
- [Chainbreaker](colosseum-i/colosseum-i-007-chainbreaker/) — `colosseum-i-007` — PENDING
- [SwiftBelt](colosseum-i/colosseum-i-008-swiftbelt/) — `colosseum-i-008` — HOUSED-IN-PALACE
- [LaZagne](colosseum-i/colosseum-i-009-lazagne/) — `colosseum-i-009` — PENDING
- [HackBrowserData / SharpChromium](colosseum-i/colosseum-i-010-hackbrowserdata/) — `colosseum-i-010` — PENDING
- [KeeThief / KeeFarce](colosseum-i/colosseum-i-011-keethief-keefarce/) — `colosseum-i-011` — PENDING
- [Mimikittenz / SharpDPAPI](colosseum-i/colosseum-i-012-sharpdpapi/) — `colosseum-i-012` — PENDING
- [linux-inject / dlinject](colosseum-i/colosseum-i-013-dlinject/) — `colosseum-i-013` — PENDING
- [Diamorphine / Reptile](colosseum-i/colosseum-i-014-diamorphine/) — `colosseum-i-014` — PENDING
- [bpftool / Tracee / eBPF-Kit](colosseum-i/colosseum-i-015-bpftool/) — `colosseum-i-015` — PENDING

## Wing: colosseum-j

- [Ligolo-ng](colosseum-j/colosseum-j-001-ligolo-ng/) — `colosseum-j-001` — PENDING
- [Chisel](colosseum-j/colosseum-j-002-chisel/) — `colosseum-j-002` — PENDING
- [sshuttle](colosseum-j/colosseum-j-003-sshuttle/) — `colosseum-j-003` — PENDING
- [Yersinia](colosseum-j/colosseum-j-004-yersinia/) — `colosseum-j-004` — PENDING
- [bettercap](colosseum-j/colosseum-j-005-bettercap/) — `colosseum-j-005` — PENDING
- [Ettercap](colosseum-j/colosseum-j-006-bettercap/) — `colosseum-j-006` — PENDING
- [macchanger](colosseum-j/colosseum-j-007-macchanger/) — `colosseum-j-007` — HOUSED-IN-PALACE
- [Scapy (infrastructure)](colosseum-j/colosseum-j-008-scapy-infrastructure/) — `colosseum-j-008` — PENDING
- [ike-scan](colosseum-j/colosseum-j-009-ike-scan/) — `colosseum-j-009` — PENDING
- [SNMPwn / onesixtyone](colosseum-j/colosseum-j-010-onesixtyone/) — `colosseum-j-010` — PENDING
- [arp-scan](colosseum-j/colosseum-j-011-arp-scan/) — `colosseum-j-011` — PENDING
- [fierce](colosseum-j/colosseum-j-012-fierce/) — `colosseum-j-012` — HOUSED-IN-PALACE
- [dnsrecon](colosseum-j/colosseum-j-013-dnsrecon/) — `colosseum-j-013` — PENDING
- [THC-IPv6](colosseum-j/colosseum-j-014-thc-ipv6/) — `colosseum-j-014` — PENDING
- [EvilDNS / dnschef](colosseum-j/colosseum-j-015-dnschef/) — `colosseum-j-015` — PENDING
- [BGPSim / GoBGP](colosseum-j/colosseum-j-016-bgpsim/) — `colosseum-j-016` — PENDING

## Wing: colosseum-k

- [Aircrack-ng](colosseum-k/colosseum-k-001-aircrack-ng/) — `colosseum-k-001` — PENDING
- [hcxdumptool](colosseum-k/colosseum-k-002-hcxdumptool/) — `colosseum-k-002` — PENDING
- [Wifiphisher / EAPHammer](colosseum-k/colosseum-k-003-wifiphisher/) — `colosseum-k-003` — PENDING
- [GNU Radio](colosseum-k/colosseum-k-004-gnuradio/) — `colosseum-k-004` — PENDING
- [Universal Radio Hacker](colosseum-k/colosseum-k-005-universal-radio-hacker/) — `colosseum-k-005` — PENDING
- [TempestSDR](colosseum-k/colosseum-k-006-tempestsdr/) — `colosseum-k-006` — PENDING
- [SatDump](colosseum-k/colosseum-k-007-satdump/) — `colosseum-k-007` — PENDING
- [Dump1090](colosseum-k/colosseum-k-008-dump1090/) — `colosseum-k-008` — PENDING
- [gr-iridium](colosseum-k/colosseum-k-009-gr-iridium/) — `colosseum-k-009` — PENDING
- [AIS-catcher](colosseum-k/colosseum-k-010-ais-catcher/) — `colosseum-k-010` — PENDING
- [rtl-amr](colosseum-k/colosseum-k-011-rtlamr/) — `colosseum-k-011` — PENDING
- [gps-sdr-sim (shielded lab only)](colosseum-k/colosseum-k-012-gps-sdr-sim/) — `colosseum-k-012` — PENDING

## Wing: colosseum-l

- [MobSF](colosseum-l/colosseum-l-001-mobsf/) — `colosseum-l-001` — PENDING
- [Frida](colosseum-l/colosseum-l-002-frida/) — `colosseum-l-002` — PENDING
- [Objection](colosseum-l/colosseum-l-003-objection/) — `colosseum-l-003` — PENDING

## Wing: colosseum-m

- [ISF](colosseum-m/colosseum-m-001-isf/) — `colosseum-m-001` — HOUSED-IN-PALACE
- [PLCScan](colosseum-m/colosseum-m-002-plcscan/) — `colosseum-m-002` — HOUSED-IN-PALACE
- [BAC0](colosseum-m/colosseum-m-003-bac0/) — `colosseum-m-003` — PENDING
- [KNXmap](colosseum-m/colosseum-m-004-knxmap/) — `colosseum-m-004` — PENDING

## Wing: colosseum-o

- [DET](colosseum-o/colosseum-o-001-det/) — `colosseum-o-001` — PENDING
- [PyExfil](colosseum-o/colosseum-o-002-pyexfil/) — `colosseum-o-002` — PENDING
- [dnscat2](colosseum-o/colosseum-o-003-dnscat2/) — `colosseum-o-003` — PENDING
- [godoh](colosseum-o/colosseum-o-004-godoh/) — `colosseum-o-004` — HOUSED-IN-PALACE
- [Steghide](colosseum-o/colosseum-o-005-steghide/) — `colosseum-o-005` — PENDING
- [Cloakify](colosseum-o/colosseum-o-006-cloakify/) — `colosseum-o-006` — PENDING
- [quiet](colosseum-o/colosseum-o-007-quiet/) — `colosseum-o-007` — PENDING
- [ggwave](colosseum-o/colosseum-o-008-ggwave/) — `colosseum-o-008` — PENDING

## Wing: colosseum-p

- [AFL++](colosseum-p/colosseum-p-001-aflplusplus/) — `colosseum-p-001` — PENDING
- [honggfuzz](colosseum-p/colosseum-p-002-honggfuzz/) — `colosseum-p-002` — PENDING
- [LibAFL](colosseum-p/colosseum-p-003-libafl/) — `colosseum-p-003` — PENDING

## Wing: colosseum-q

- [SpiderFoot](colosseum-q/colosseum-q-001-spiderfoot/) — `colosseum-q-001` — PENDING
- [Maltego CE](colosseum-q/colosseum-q-002-maltego-ce/) — `colosseum-q-002` — OBTAIN-PENDING
- [Maigret](colosseum-q/colosseum-q-003-maigret/) — `colosseum-q-003` — PENDING
- [Sherlock](colosseum-q/colosseum-q-004-sherlock/) — `colosseum-q-004` — HOUSED-IN-PALACE

## Wing: colosseum-r

- [Evilginx](colosseum-r/colosseum-r-001-evilginx/) — `colosseum-r-001` — PENDING
- [GoPhish](colosseum-r/colosseum-r-002-gophish/) — `colosseum-r-002` — PENDING
- [FaceFusion](colosseum-r/colosseum-r-003-facefusion/) — `colosseum-r-003` — PENDING
- [RVC](colosseum-r/colosseum-r-004-rvc/) — `colosseum-r-004` — PENDING
- [DeepFaceLive](colosseum-r/colosseum-r-005-deepfacelive/) — `colosseum-r-005` — PENDING
- [Bob](colosseum-r/colosseum-r-006-bob/) — `colosseum-r-006` — PENDING

## Wing: colosseum-s

- [PowerCLI / vCenter tools](colosseum-s/colosseum-s-001-powercli-vcenter-tools/) — `colosseum-s-001` — OBTAIN-PENDING
- [ipmitool / BMC audit scripts](colosseum-s/colosseum-s-002-ipmitool/) — `colosseum-s-002` — PENDING
- [PRET](colosseum-s/colosseum-s-003-pret/) — `colosseum-s-003` — PENDING
- [SIPVicious](colosseum-s/colosseum-s-004-sipvicious/) — `colosseum-s-004` — PENDING
- [DICOM tools / PyDicom](colosseum-s/colosseum-s-005-pydicom/) — `colosseum-s-005` — PENDING
- [HL7apy](colosseum-s/colosseum-s-006-hl7apy/) — `colosseum-s-006` — PENDING
- [PyRFC / Bizploit / Meta-SAP](colosseum-s/colosseum-s-007-pyrfc-bizploit-meta-sap/) — `colosseum-s-007` — PENDING
- [ISO8583 tools / PyISO8583](colosseum-s/colosseum-s-008-pyiso8583/) — `colosseum-s-008` — PENDING
- [Nmap NSE mainframe scripts](colosseum-s/colosseum-s-009-nmap-nse-mainframe/) — `colosseum-s-009` — PENDING
- [TShOcker](colosseum-s/colosseum-s-010-tshocker/) — `colosseum-s-010` — PENDING

## Wing: colosseum-t

- [Proxmark3 (Iceman)](colosseum-t/colosseum-t-001-proxmark3-iceman/) — `colosseum-t-001` — PENDING
- [ChipWhisperer](colosseum-t/colosseum-t-002-chipwhisperer/) — `colosseum-t-002` — PENDING
- [OpenOCD](colosseum-t/colosseum-t-003-openocd/) — `colosseum-t-003` — PENDING
- [Flashrom](colosseum-t/colosseum-t-004-flashrom/) — `colosseum-t-004` — PENDING
- [PulseView / sigrok](colosseum-t/colosseum-t-005-pulseview-sigrok/) — `colosseum-t-005` — PENDING
- [Bus Pirate / Shikra](colosseum-t/colosseum-t-006-bus-pirate/) — `colosseum-t-006` — PENDING
- [PCILeech](colosseum-t/colosseum-t-007-pcileech/) — `colosseum-t-007` — PENDING
- [P4wnP1 A.L.O.A.](colosseum-t/colosseum-t-008-p4wnp1/) — `colosseum-t-008` — PENDING
- [Hak5 (Rubber Ducky / Bash Bunny)](colosseum-t/colosseum-t-009-hak5/) — `colosseum-t-009` — HOUSED-IN-PALACE
- [PoisonTap](colosseum-t/colosseum-t-010-poisontap/) — `colosseum-t-010` — PENDING
- [RFIDler](colosseum-t/colosseum-t-011-rfidler/) — `colosseum-t-011` — PENDING
- [NFCGate](colosseum-t/colosseum-t-012-nfcgate/) — `colosseum-t-012` — PENDING
- [MAVProxy](colosseum-t/colosseum-t-013-mavproxy/) — `colosseum-t-013` — PENDING
- [DJI DroneID-Receiver](colosseum-t/colosseum-t-014-dji-droneid-receiver/) — `colosseum-t-014` — PENDING
- [can-utils](colosseum-t/colosseum-t-015-can-utils/) — `colosseum-t-015` — PENDING
- [CaringCaribou](colosseum-t/colosseum-t-016-caringcaribou/) — `colosseum-t-016` — PENDING
- [Kayak / UDSim](colosseum-t/colosseum-t-017-kayak-udsim/) — `colosseum-t-017` — PENDING
- [rowhammer-test / TRRespass](colosseum-t/colosseum-t-018-rowhammer-test-trrespass/) — `colosseum-t-018` — PENDING

## Wing: colosseum-u

- [DetectionLab](colosseum-u/colosseum-u-001-detectionlab/) — `colosseum-u-001` — PENDING
- [Security Onion](colosseum-u/colosseum-u-002-security-onion/) — `colosseum-u-002` — PENDING
- [srsRAN / Open5GS](colosseum-u/colosseum-u-003-open5gs/) — `colosseum-u-003` — PENDING
- [SigPloit](colosseum-u/colosseum-u-004-sigploit/) — `colosseum-u-004` — PENDING
- [ROS-PenTesting / ROS2-Security-Tools](colosseum-u/colosseum-u-005-ros-pentesting-ros2-security-tools/) — `colosseum-u-005` — PENDING
- [GridLAB-D](colosseum-u/colosseum-u-006-gridlab-d/) — `colosseum-u-006` — PENDING

## Wing: colosseum-v

- [RsaCtfTool](colosseum-v/colosseum-v-001-rsactftool/) — `colosseum-v-001` — PENDING
- [PadBuster](colosseum-v/colosseum-v-002-padbuster/) — `colosseum-v-002` — HOUSED-IN-PALACE
- [Untwister](colosseum-v/colosseum-v-003-untwister/) — `colosseum-v-003` — HOUSED-IN-PALACE
- [Z3 (infrastructure)](colosseum-v/colosseum-v-004-z3-infrastructure/) — `colosseum-v-004` — PENDING
- [OQS-OpenSSL](colosseum-v/colosseum-v-005-oqs-openssl/) — `colosseum-v-005` — PENDING
- [CHIPSEC](colosseum-v/colosseum-v-006-chipsec/) — `colosseum-v-006` — PENDING
- [Honeyscanner](colosseum-v/colosseum-v-007-honeyscanner/) — `colosseum-v-007` — PENDING
- [Slither](colosseum-v/colosseum-v-008-slither/) — `colosseum-v-008` — PENDING
- [Foundry](colosseum-v/colosseum-v-009-foundry/) — `colosseum-v-009` — PENDING
- [Mythril](colosseum-v/colosseum-v-010-mythril/) — `colosseum-v-010` — PENDING
- [CRXcavator](colosseum-v/colosseum-v-011-crxcavator/) — `colosseum-v-011` — HOUSED-IN-PALACE
- [ExtAnalysis](colosseum-v/colosseum-v-012-extanalysis/) — `colosseum-v-012` — PENDING
- [dnSpyEx / ILSpy](colosseum-v/colosseum-v-013-dnspyex/) — `colosseum-v-013` — PENDING
- [asar](colosseum-v/colosseum-v-014-asar/) — `colosseum-v-014` — PENDING
- [Volatility 3](colosseum-v/colosseum-v-015-volatility3/) — `colosseum-v-015` — PENDING
- [RegRipper / samdump2](colosseum-v/colosseum-v-016-regripper/) — `colosseum-v-016` — PENDING
- [air-gap covert-channel PoCs (research)](colosseum-v/colosseum-v-017-air-gap-covert-channel-pocs-research/) — `colosseum-v-017` — NO-SOURCE
- [LED/optical PoCs (research)](colosseum-v/colosseum-v-018-led-optical-pocs-research/) — `colosseum-v-018` — NO-SOURCE
- [GPU memory dump PoCs (research)](colosseum-v/colosseum-v-019-gpu-memory-dump-pocs-research/) — `colosseum-v-019` — NO-SOURCE
- [CareLink/Medtronic decoders (lab research)](colosseum-v/colosseum-v-020-carelink-medtronic-decoders-lab-research/) — `colosseum-v-020` — NO-SOURCE
- [OpenQKD harnesses (category)](colosseum-v/colosseum-v-021-openqkd-harnesses-category/) — `colosseum-v-021` — NO-SOURCE

## Wing: companions

- [amicontained (companion of CDK-Zero slot)](companions/extra-amicontained-amicontained/) — `extra-amicontained` — PENDING
- [TRRespass (companion of rowhammer-test slot)](companions/extra-trrespass-trrespass/) — `extra-trrespass` — PENDING

Snapshots are HEAD trees via the Git Data API (byte-identical, verified per room); full commit history remains at each upstream. The 19 individual mirror repos created earlier under ronininc remain untouched pending the owner's ruling.
