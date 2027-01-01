# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

<!-- insertion marker -->
## Unreleased

<small>[Compare with latest](https://github.com/kecsi-san/homelab/compare/v0.3.0...HEAD)</small>

### Features

- send the kube nodes' system mail through the edge, replacing Exim ([f3ebe08](https://github.com/kecsi-san/homelab/commit/f3ebe08255f0fe79224b2b04f9ce4c439e9ca710) by Zoltan K).
- send prolion's system mail through the WireGuard tunnel ([28fe2d0](https://github.com/kecsi-san/homelab/commit/28fe2d0f4c1a4c62404b8b37e20f9a306835e26c) by Zoltan K).
- let prolion mail the edge through the tunnel, add a client peer ([0f22741](https://github.com/kecsi-san/homelab/commit/0f22741845f084d4c62c71803dcb3525c71f3f41) by Zoltan K).
- switch internet access on and off, off by default ([725cc18](https://github.com/kecsi-san/homelab/commit/725cc18fa35379b8cef27dd595e985526e9b8081) by Zoltan K).
- advertise the edge address, redirect LAN players on the router ([8468c2d](https://github.com/kecsi-san/homelab/commit/8468c2d7bd8db520151ff2e81d5641797f8790a6) by Zoltan K).
- advertise the edge address alongside the LAN one ([f1a793d](https://github.com/kecsi-san/homelab/commit/f1a793d5aa1f4c9e38002a8fefbbcd100a5de37a) by Zoltan K).
- relay Minecraft through a WireGuard hub on the edge ([b25146f](https://github.com/kecsi-san/homelab/commit/b25146ffc5183464e20abb98c00866e96a2ce85e) by Zoltan K).
- keep software RAID alerts configured ([0ba6261](https://github.com/kecsi-san/homelab/commit/0ba62615fe38deacac2c7ec0cf98f8bad37760f5) by Zoltan K).
- manage cert-manager with ArgoCD, starting at v1.16.5 ([cd7c983](https://github.com/kecsi-san/homelab/commit/cd7c983473a3350dff1a090db369cd570e786775) by Zoltan K).
- send-only SMTP accounts and Postfix relay client for fileservers ([34a59c1](https://github.com/kecsi-san/homelab/commit/34a59c15c9353c638b54026dbe82717c4fb419e0) by Zoltan K).
- deploy bash aliases ([b5c7361](https://github.com/kecsi-san/homelab/commit/b5c73616ca8af4ce497b1271f514e26c10e372d7) by Zoltan K).
- add rolling firmware update playbook ([50d4366](https://github.com/kecsi-san/homelab/commit/50d4366f5353b856f321c76ecb527f3162575b35) by Zoltan K).
- upgrade brew casks, report pending reboots and firmware ([d65b7c6](https://github.com/kecsi-san/homelab/commit/d65b7c6b822ebd2e00b5f408ff1ca6965334472b) by Zoltan K).
- deploy bash aliases to kube hosts ([1391e5f](https://github.com/kecsi-san/homelab/commit/1391e5fbbafb087f0fce9e0e0f58916e7056bb91) by Zoltan K).

### Bug Fixes

- publish the NetherNet ports on the LAN address ([8073a85](https://github.com/kecsi-san/homelab/commit/8073a85d91e1db3a4728f608bab3467cd1d685be) by Zoltan K).
- use the RakNet transport so UDP 19132 works again ([ea4b982](https://github.com/kecsi-san/homelab/commit/ea4b982680061aaf9e83028e38812e965f0bc445) by Zoltan K).
- restart the tunnel when the private key is regenerated ([723ccf0](https://github.com/kecsi-san/homelab/commit/723ccf01ca002c8838ec7f8ccfb17a5f1870d0d3) by Zoltan K).
- accept a JSON string host list from Vault ([e744c05](https://github.com/kecsi-san/homelab/commit/e744c0573b4be483fd0e47cd8b575a114e62534f) by Zoltan K).
- set kube_owner to root, required with Cilium by Kubespray 2.32 ([cf680f0](https://github.com/kecsi-san/homelab/commit/cf680f0e5c0d603f5cf2513c626680fdf3cfbffa) by Zoltan K).
- don't prompt during apt autoremove ([89fa126](https://github.com/kecsi-san/homelab/commit/89fa12682eaacc3b648bdc0bcb3b4bfd2deab666) by Zoltan K).
- don't prompt during brew-maintenance upgrade ([841624c](https://github.com/kecsi-san/homelab/commit/841624c2be6031e94f9fb784ccfacbb6e9072b80) by Zoltan K).
- stop writing Language and XSession to AccountsService ([ce3d9bf](https://github.com/kecsi-san/homelab/commit/ce3d9bfd79bb215958055707afb4cc629b30e94a) by Zoltan K).
- update pinned versions and make the new binaries take effect ([91c58c9](https://github.com/kecsi-san/homelab/commit/91c58c9cbcc2633cc7f49de1ba049154a34e295f) by Zoltan K).

### Reverts

- advertise only the LAN address ([dd7d6bc](https://github.com/kecsi-san/homelab/commit/dd7d6bc88fdeef15658d1082cb2627b2d963de74) by Zoltan K).

<!-- insertion marker -->
## [v0.3.0](https://github.com/kecsi-san/homelab/releases/tag/v0.3.0) - 2026-12-30

<small>[Compare with v0.2.0](https://github.com/kecsi-san/homelab/compare/v0.2.0...v0.3.0)</small>

### Features

- add setup_monitoring-tools with sysstat and nvme-cli ([377a12a](https://github.com/kecsi-san/homelab/commit/377a12a80b546b3091a5ea63a8f3d81a4eb13752) by Zoltan K).
- serve kecskemethy.hu from its Hugo repository ([70b9fdf](https://github.com/kecsi-san/homelab/commit/70b9fdf40043ba6e5828660e5ef0094115a06904) by Zoltan K).
- add a deploy account for the kecskemethy-sites repositories ([dfb4c02](https://github.com/kecsi-san/homelab/commit/dfb4c02412034d4e2182ad752318c5d1efdbad3c) by Zoltan K).
- add kecskemethy.com and .net sites with a www redirect ([571fc59](https://github.com/kecsi-san/homelab/commit/571fc5995a24ca637f010fecfa2a72704a818a55) by Zoltan K).
- retire the legacy EC2 instance, protect the edge ([4666d0e](https://github.com/kecsi-san/homelab/commit/4666d0e53d6d256965acfb315db550a3ee3ed7c5) by Zoltan K).
- cut over to the new edge instance ([dcd3f37](https://github.com/kecsi-san/homelab/commit/dcd3f37eff4afdf20c304db913f268d891bbd77f) by Zoltan K).
- add setup_chkrootkit role for the daily job and its baseline ([d8257d9](https://github.com/kecsi-san/homelab/commit/d8257d9b0270ce4f837bf49ed98c4aaa20916b65) by Zoltan K).
- codify the legacy host's Lynis fixes as roles ([d602877](https://github.com/kecsi-san/homelab/commit/d6028775978bb82ba3370f6b8c91a223a7e5f9e1) by Zoltan K).
- enable geoip and the firewall with the GitHub Actions allowlist ([a8676c4](https://github.com/kecsi-san/homelab/commit/a8676c4964a59438c9bd7e6f0480b92c63a30c67) by Zoltan K).
- GitHub Actions SSH allowlist role and ipset input for the firewall ([6f094ee](https://github.com/kecsi-san/homelab/commit/6f094eef94018c87e288c5a1f663a5df462030e3) by Zoltan K).
- upgrade to 9.1.1 (Production line), init container migrates the config ([e00078c](https://github.com/kecsi-san/homelab/commit/e00078c200ecf1e8538e64da5855d1721bf2c492) by Zoltan K).
- let deploy accounts log in with a key alone ([fd762a9](https://github.com/kecsi-san/homelab/commit/fd762a9c93208f81b3d6081b7ab714c3a7bee87f) by Zoltan K).
- share the SSH control socket on both EC2 hosts ([8f16296](https://github.com/kecsi-san/homelab/commit/8f1629605a24da1ed2857d085c91d0d47e21ffe5) by Zoltan K).
- share the SSH control socket with interactive sessions on the edge host ([7278402](https://github.com/kecsi-san/homelab/commit/7278402fbe23b2a55f3207bc6d3f8f8f92a88f9e) by Zoltan K).
- optional subject prefix for the report mail ([01100d9](https://github.com/kecsi-san/homelab/commit/01100d9868b5944f65ec0460c98c5ecb3132e242) by Zoltan K).
- Route53 A record for the new edge instance ([ee9936c](https://github.com/kecsi-san/homelab/commit/ee9936ce07d2e6b386971b7fd915b3c68036b188) by Zoltan K).
- prepare the Phase 6 instance, no Homebrew, safe playbook targeting ([62d1c3b](https://github.com/kecsi-san/homelab/commit/62d1c3b3d6b6afc044e591bf1628bbc9bea6c214) by Zoltan K).
- prune the clone snapshots every VolSync backup leaves behind ([368fed9](https://github.com/kecsi-san/homelab/commit/368fed92da2e0b8eeb1eee1a22d1794f7fa6a6ce) by Zoltan K).
- custom MAIL FROM subdomain per sender domain, targeted apply notes ([2f9a365](https://github.com/kecsi-san/homelab/commit/2f9a3652201c33a4af0022133322d2372da73a84) by Zoltan K).
- relay Microsoft consumer recipients through Amazon SES ([4d86e03](https://github.com/kecsi-san/homelab/commit/4d86e03b7ce994fb4c008947e21933826cb84100) by Zoltan K).
- upgrade runner from 12.13.2 to 13.2.1 ([ae3dfd7](https://github.com/kecsi-san/homelab/commit/ae3dfd73af558d12eeb1f19f1b660b4e31ff3c99) by Zoltan K).
- upgrade from 10 to 15.0.11 LTS, pin exact patch tag ([37fbab4](https://github.com/kecsi-san/homelab/commit/37fbab46dd87aaedb4a38313fbdf876059f913e1) by Zoltan K).
- manage the Claude Code status bar config ([08e3cc6](https://github.com/kecsi-san/homelab/commit/08e3cc6e2b97f7f9b8885a47e556de02e2cbc600) by Zoltan Kecskemethy).
- sync epam theme with local tweaks ([8af1bb3](https://github.com/kecsi-san/homelab/commit/8af1bb3ac033232e84cb3ad4697685cd03ae83c4) by Zoltan Kecskemethy).
- weekly systemd timer pruning unused container images ([9a574f3](https://github.com/kecsi-san/homelab/commit/9a574f355d12ae2107d42e041384c768e7e10775) by Zoltan K).
- default to 2 data replicas per volume ([37e15e1](https://github.com/kecsi-san/homelab/commit/37e15e1573b35a98893f1365cecd256ea914d663) by Zoltan K).
- optional report mail after each backup run ([971aa85](https://github.com/kecsi-san/homelab/commit/971aa8559311339bbff29f028c1740319220ac89) by Zoltan K).
- delete PVC-backed pods in parallel and log per-pod time ([d96081a](https://github.com/kecsi-san/homelab/commit/d96081a2ef6f887fa10771e90ca41d4e93cca5c5) by Zoltan K).
- cut the k8s postgres cluster from 3 to 2 instances ([2e05b86](https://github.com/kecsi-san/homelab/commit/2e05b864169b893de2d7c1eeb422f72e8f807995) by Zoltan K).
- rspamd_disabled_rbls switches off Rspamd rbl entries ([303ca10](https://github.com/kecsi-san/homelab/commit/303ca10680c3bc086505ca5aa31d109c88687c09) by Zoltan K).
- AllowStreamLocalForwarding as a variable, default off ([c764c87](https://github.com/kecsi-san/homelab/commit/c764c87ac7f7e9e725e50b5c18e63a754c5c7b3d) by Zoltan K).
- optional catch-all vhost, OCSP stapling as a variable ([c6595b8](https://github.com/kecsi-san/homelab/commit/c6595b8104a7b735a8013b1be9e309fdea1a4967) by Zoltan K).
- non-wildcard acme-dns certs, public URL for the Piler UI ([698e3dc](https://github.com/kecsi-san/homelab/commit/698e3dcefd59391a63ded37ce075b6d856b79940) by Zoltan K).
- optional mail archive feed (always_bcc plus transport map) ([ae9d627](https://github.com/kecsi-san/homelab/commit/ae9d6273fee4f6c7ef10bbb8bc235f28f4655a05) by Zoltan K).
- rotate container logs ([4d2362a](https://github.com/kecsi-san/homelab/commit/4d2362a4a47621e7e985d2f5944bc8eb11a09e94) by Zoltan K).
- add setup_piler-docker ([6274d04](https://github.com/kecsi-san/homelab/commit/6274d044cfadb7d30a3250c6f8b02f95f8293e31) by Zoltan K).
- per-host repository init and weekly retention ([0c4ad69](https://github.com/kecsi-san/homelab/commit/0c4ad6952f54f0504245fea36f186b9d7bf01a8b) by Zoltan K).
- mail_virtual_entries and mail_extra_destinations ([e45b2cc](https://github.com/kecsi-san/homelab/commit/e45b2cc0ee98567728b43250d6767f76391638b5) by Zoltan K).
- supplied TLS certificate, per-domain DKIM, trusted relays, Sieve ([dc96579](https://github.com/kecsi-san/homelab/commit/dc96579e5e18ea09720ddf1a17ec773ebeae2387) by Zoltan K).
- add setup_restic-backup ([59f3e52](https://github.com/kecsi-san/homelab/commit/59f3e52ec0df8bccd11e981efda38bd43a37aae8) by Zoltan K).
- optional gid and password_hash per user ([80bc23a](https://github.com/kecsi-san/homelab/commit/80bc23aab479225786efe4b1028ed1cc7484c084) by Zoltan K).
- add configure_hostname for host name, FQDN and /etc/hosts ([e20f522](https://github.com/kecsi-san/homelab/commit/e20f522a819651b1d6a9d2870e679416f1d66bdf) by Zoltan K).
- fail2ban drop-in from variables ([53fdddb](https://github.com/kecsi-san/homelab/commit/53fdddb4472abdbf46d7be85f50d1b8c5916383f) by Zoltan K).
- host iptables firewall in its own chain ([63766f8](https://github.com/kecsi-san/homelab/commit/63766f8f52334e8fcd106f235c690afb99f0d96c) by Zoltan K).
- keep xt_geoip firewall data fresh from geoipupdate ([497ff30](https://github.com/kecsi-san/homelab/commit/497ff300af3fd68760fb193c4d38ec5e963167ad) by Zoltan K).
- add ec2/maxmind-geoip Vault placeholder ([26b871d](https://github.com/kecsi-san/homelab/commit/26b871dc657ece11989e4ce3f1bb48afb9b5c9a6) by Zoltan K).
- logo prefixes in drawio zone headers ([b2c199f](https://github.com/kecsi-san/homelab/commit/b2c199f83e7faa97a03642731e5c38c6f2475654) by Zoltan K).
- draw.io infrastructure map v0.2 (connectors) and v0.3 (block arrows) ([0547499](https://github.com/kecsi-san/homelab/commit/0547499944902d05cc17df4e1a0df330ac31c4a9) by Zoltan K).
- dark-mode infrastructure map v0.2 with network flow ([3d05885](https://github.com/kecsi-san/homelab/commit/3d0588506c6c8f6ec83e1602ee6201f7cb7d128a) by Zoltan K).
- add resource requests and memory limit ([bf3a04a](https://github.com/kecsi-san/homelab/commit/bf3a04a014a4af3eba2c3ac44525c32c5d125ba0) by Zoltan K).
- alert on inactive CNPG replication slots ([49a2781](https://github.com/kecsi-san/homelab/commit/49a27819a487873ed904fe27b04ef53556e82305) by Zoltan K).
- unpin workstation helm, move to v4 ([f83b391](https://github.com/kecsi-san/homelab/commit/f83b391702b8bc2cdb738ee1b065b614c9a971b7) by Zoltan K).
- bump chart to 10.8.1 (v3.5.2), adopt unmanaged k8s release ([f9e0479](https://github.com/kecsi-san/homelab/commit/f9e0479c6f41038b8734ccf6dfc076ead992419f) by Zoltan K).
- k3s batch B, migrate Authentik's own credentials to Vault ([a903bbe](https://github.com/kecsi-san/homelab/commit/a903bbeb41403c4dda533276f83ede358795fcf8) by Zoltan K).
- k3s batch A, migrate 11 of 13 SealedSecrets to Vault ([64a9039](https://github.com/kecsi-san/homelab/commit/64a90396ea3c670fa5c27c6e8d801615c624207b) by Zoltan K).
- install External Secrets Operator on k3s ([251e91f](https://github.com/kecsi-san/homelab/commit/251e91ff4f43b60f38877f093043358fdc613f0b) by Zoltan K).
- scope ESO AppRole per cluster ahead of the k3s migration ([dafa06a](https://github.com/kecsi-san/homelab/commit/dafa06a15a6929de055083bc8e2650a506d89b72) by Zoltan K).
- batch 6b, migrate Authentik's own credentials to Vault ([8be30e3](https://github.com/kecsi-san/homelab/commit/8be30e33231ac73282aca5bc9ca2419c5bd97454) by Zoltan K).
- batch 6a, migrate backstage's combined secret to Vault ([6ad5e49](https://github.com/kecsi-san/homelab/commit/6ad5e494191a41d6d3086f86e3d1735e310cfcb8) by Zoltan K).
- batch 5, migrate CNPG DB credential pairs to Vault ([db20180](https://github.com/kecsi-san/homelab/commit/db201801304fc92bdbf4b70db01a148cfafc310b) by Zoltan K).
- batch 4, migrate OAuth2 client secrets to Vault ([8d5081f](https://github.com/kecsi-san/homelab/commit/8d5081f6dfaac31b57090c9cf0be8139e3fb3af5) by Zoltan K).
- batch 3, migrate forgejo bootstrap secrets to Vault ([949cdae](https://github.com/kecsi-san/homelab/commit/949cdae97d93362f934e0f66ba18d484fcada1b5) by Zoltan K).
- batch 2, migrate standalone single-app secrets to Vault ([e09abe2](https://github.com/kecsi-san/homelab/commit/e09abe247e4038ebde6cb5889f5a4f0be1a1445e) by Zoltan K).
- batch 1, migrate VolSync restic credentials to Vault ([c123aa4](https://github.com/kecsi-san/homelab/commit/c123aa45f7b46912852a48803a6ee81c574f2d71) by Zoltan K).
- pilot Vault-backed secrets for k8s, starting with OpenCloud ([4d1b887](https://github.com/kecsi-san/homelab/commit/4d1b887f2ed168ea618ebe02674401f603056e02) by Zoltan K).
- promote OpenCloud from trial to a real GitOps app ([74a1f4d](https://github.com/kecsi-san/homelab/commit/74a1f4d9f21b052fc84f4ab09a641e268e35cf24) by Zoltan K).
- add OpenCloud trial to k8s dashboard ([72bdc4c](https://github.com/kecsi-san/homelab/commit/72bdc4c84b836fbc828d3d1a7be48395079c7705) by Zoltan K).
- add OpenCloud OAuth2 application to Authentik blueprints ([f5ca2ef](https://github.com/kecsi-san/homelab/commit/f5ca2ef52f9d034302f176610c118586da671e35) by Zoltan K).
- add OpenCloud OAuth2 application to Authentik blueprints ([c3df5d8](https://github.com/kecsi-san/homelab/commit/c3df5d809f75ae2969e836724774e31fcae2dfdb) by Zoltan K).
- give prolion a public DNS name, fix sender-domain rejection ([315a093](https://github.com/kecsi-san/homelab/commit/315a0930fcd301a5cc6ed2520d6052bb120f28dd) by Zoltan K).
- allowlist prolion's HELO hostname to fix rejected mail ([f7ac43b](https://github.com/kecsi-san/homelab/commit/f7ac43b5e4a300b524aae3c27851ac77920555f0) by Zoltan K).
- add repo-level justfile as single command entry point ([262323c](https://github.com/kecsi-san/homelab/commit/262323cfdb96aa75d43a00655a8d873eecc78c0b) by Zoltan Kecskemethy).
- auto-uncordon nodes a few minutes after boot ([ef3638c](https://github.com/kecsi-san/homelab/commit/ef3638cc7d352a225eddd9d52c21214dfab70820) by Zoltan K).
- add graceful cluster shutdown playbook, raise grace periods ([37a6e1c](https://github.com/kecsi-san/homelab/commit/37a6e1c459bade75e3d0a01952e98baac353fb09) by Zoltan K).
- restore player allowlist ([01e93aa](https://github.com/kecsi-san/homelab/commit/01e93aa13f04696c13c9994590309254997e409c) by Zoltan K).
- load existing world save instead of generated one ([618e1db](https://github.com/kecsi-san/homelab/commit/618e1db025ffff9023374f61cc6f6259776624ab) by Zoltan K).

### Bug Fixes

- declare the pre-delete finalizers ArgoCD 3.6 adds to longhorn ([d2f82b0](https://github.com/kecsi-san/homelab/commit/d2f82b017cf8a09d42d5980ffc9f2bebd8bbbe79) by Zoltan K).
- apply vhost overrides when creating missing docroots ([39c1adb](https://github.com/kecsi-san/homelab/commit/39c1adb942298e733f3979db8166b4ce35119314) by Zoltan K).
- use UID 1012 for the deploy account, ssm-user holds 1011 ([29eb18e](https://github.com/kecsi-san/homelab/commit/29eb18e25630359d8436bc862383a9bf403673a0) by Zoltan K).
- give new certificates a temporary port 80 vhost ([4a39f75](https://github.com/kecsi-san/homelab/commit/4a39f758f43d27617f03af0726867cdaec911f89) by Zoltan K).
- let check mode pass when enabling a new vhost ([bcae9fa](https://github.com/kecsi-san/homelab/commit/bcae9fa810cd5c0cd36959394ede2691d21d14f5) by Zoltan K).
- allow the mail server to send for the Route53 domains ([1ebe66f](https://github.com/kecsi-san/homelab/commit/1ebe66f74e76743bb6d9b3d2732dd5b8cc2de896) by Zoltan K).
- keep the key of certificates that DANE records pin ([f2cea50](https://github.com/kecsi-san/homelab/commit/f2cea506aa98bf39c6c990b6061a5a5be695173d) by Zoltan K).
- keep the node exporter off the edge instance ([1002159](https://github.com/kecsi-san/homelab/commit/100215909eb640c7c0198f0deedd917393e9ae33) by Zoltan K).
- keep the SES relay lines and stop reinstalling Node.js ([fb86796](https://github.com/kecsi-san/homelab/commit/fb86796a9c894b11b9955ffeda660639deef2002) by Zoltan K).
- name the imported plays for ansible-lint ([d0cd4e2](https://github.com/kecsi-san/homelab/commit/d0cd4e2483778f56e0fd69bc5a52ecdb7a6236a2) by Zoltan K).
- purge the Exim packages Postfix replaces ([54a4009](https://github.com/kecsi-san/homelab/commit/54a4009e8a6af74ba8ee842e1dad7c7ea1fe5195) by Zoltan K).
- raise MaxSessions default to 10 so connection sharing works ([5dbb1db](https://github.com/kecsi-san/homelab/commit/5dbb1dba0b929862bc61bc3eacae2edaf402ad36) by Zoltan K).
- log only status lines from 'init --diff', its diff output contains secrets ([878a2ea](https://github.com/kecsi-san/homelab/commit/878a2ea708f28698858eea873240a1c07d1e2cd8) by Zoltan K).
- unset IDM_ADMIN_PASSWORD for 'init --diff' and fail the init container on errors ([ad85f6b](https://github.com/kecsi-san/homelab/commit/ad85f6b92852573651452b8636d4822fefdbe8aa) by Zoltan K).
- add distlib to the ansible-core tool so ansible-galaxy can install git collections ([c44ab2f](https://github.com/kecsi-san/homelab/commit/c44ab2ff6ac50f0ac9d95a93d5d13e975a333942) by Zoltan K).
- sync with ServerSideApply, CRD exceeds the 262KB apply limit ([dc1b23a](https://github.com/kecsi-san/homelab/commit/dc1b23afb5930edec3682a9621fcd5177c750f51) by Zoltan K).
- keep the edge from writing DKIM keys to Vault ([90c47db](https://github.com/kecsi-san/homelab/commit/90c47db8d7f871d5d9a1f470d523dba345a7a2f6) by Zoltan K).
- restart Postfix after main.cf changes ([3fa3215](https://github.com/kecsi-san/homelab/commit/3fa321554e54206acf2a8aa02229fb711fa0c7ea) by Zoltan K).
- judge mail from trusted relays by the real client, optional forged-sender rule ([e027ef5](https://github.com/kecsi-san/homelab/commit/e027ef53b528fcf75d5855348fb32eb5e545cc0e) by Zoltan K).
- DefaultDependencies=no on the boot unit, breaks an ordering cycle ([c2e0a25](https://github.com/kecsi-san/homelab/commit/c2e0a25edbf89a558478c4fd24282ecb45cc19c2) by Zoltan K).
- match unresolved templates with a regex, a literal braces pair breaks the when ([e747d85](https://github.com/kecsi-san/homelab/commit/e747d851da34de937f735a9d3620562506e9d31e) by Zoltan K).
- skip ssh_key values that are unresolved templates ([6af717e](https://github.com/kecsi-san/homelab/commit/6af717e0035ce715e0b92e1ce6390ee328ad9d21) by Zoltan K).
- add passlib to the ansible-core tool ([f219d3e](https://github.com/kecsi-san/homelab/commit/f219d3e86c445c33ec5ba19e2b9d4fc6f31eddfc) by Zoltan K).
- tolerate an already-clean /etc at the initial commit ([ce22084](https://github.com/kecsi-san/homelab/commit/ce2208464e6fb0b7cfda18d27329e9a1a41ca08a) by Zoltan K).
- give etckeeper a non-personal git identity on the EC2 hosts ([d4c4ea7](https://github.com/kecsi-san/homelab/commit/d4c4ea7a988ede25fdc772e977830d3b482cf046) by Zoltan K).
- install gnupg, apt_repository needs a gpg binary on minimal images ([c4bbc24](https://github.com/kecsi-san/homelab/commit/c4bbc2452b53a79a19d8eeec73f38cb8b7ceb566) by Zoltan K).
- install duo-unix before configure_duo-ssh; fix the Duo apt repo URL case ([cde1fe0](https://github.com/kecsi-san/homelab/commit/cde1fe0f703c52a6050e9c3b725ff8fe772d7ad1) by Zoltan K).
- make the role usable under --check ([a311c23](https://github.com/kecsi-san/homelab/commit/a311c23c689f4a1ce1a5d663c40190531fa24bfb) by Zoltan K).
- give the VolSync mover an fsGroup so restic can write its cache ([fc726f0](https://github.com/kecsi-san/homelab/commit/fc726f03df4209473bda434f3c48b9733d8c7f58) by Zoltan K).
- set a CA file when none exists, leave global SASL option alone ([09ae525](https://github.com/kecsi-san/homelab/commit/09ae5256f6e62b85b988da8e212c2920e61b880e) by Zoltan K).
- restart chrony via task, not handler ([f0b2556](https://github.com/kecsi-san/homelab/commit/f0b255636a943f59ce86a9f434f20a94611427ac) by Zoltan K).
- drop always tag from install_linuxbrew ([a7ef7aa](https://github.com/kecsi-san/homelab/commit/a7ef7aa0c8785acf3d558e3a0d1b0255ecf1e18a) by Zoltan K).
- drop unused grafana PVC block; close out 2026-11-08 follow-ups in TODO ([2468990](https://github.com/kecsi-san/homelab/commit/2468990efc0a7478543a438131ee5113dd160ed2) by Zoltan K).
- move service type under service.spec for chart 42.3 ([4172a5c](https://github.com/kecsi-san/homelab/commit/4172a5ca278838ff3d45a92e3b1f6aa9815abf6a) by Zoltan K).
- look up system users through proxymap in local_recipient_maps ([653c946](https://github.com/kecsi-san/homelab/commit/653c94600ad0073b6dbe86da9551a402ecb5dab0) by Zoltan K).
- pin 2026.10.3 for the eMudhra cert compromise, roll without downtime ([e8f171b](https://github.com/kecsi-san/homelab/commit/e8f171b896a2c7e4bb79b0b32961787ab69c6f99) by Zoltan K).
- remove ntpsec before installing chrony ([6e16277](https://github.com/kecsi-san/homelab/commit/6e16277011b5f8695f87571c408fb191ed2fc513) by Zoltan K).
- wait 300s before failing over so cold boots stop minting timelines ([0a06cdc](https://github.com/kecsi-san/homelab/commit/0a06cdcdf27806da1592f289674ee3f49c4cc436) by Zoltan K).
- cap slot WAL retention, document the reliable replica rebuild ([1f9421d](https://github.com/kecsi-san/homelab/commit/1f9421de786936913aefad22372e3abc46dbfb2f) by Zoltan K).
- docker_users lists who joins the docker group ([c41354f](https://github.com/kecsi-san/homelab/commit/c41354fcedb3e66749ae6cb59037b49dbb777204) by Zoltan K).
- the web user must be able to read /etc/piler ([d185dfb](https://github.com/kecsi-san/homelab/commit/d185dfb8166df32d08144a11642a0a239be8879e) by Zoltan K).
- Rspamd adds the spam header (Debian's milter_headers is empty) ([9bca676](https://github.com/kecsi-san/homelab/commit/9bca67604867377952f2e506dbc041116a6c6c33) by Zoltan K).
- strip the domain from recipients so LMTP finds the system user ([f8f92c9](https://github.com/kecsi-san/homelab/commit/f8f92c9caf51ee79af3a1f7f22c5b00139ae03db) by Zoltan K).
- one failing directory no longer aborts the others ([d95f4e1](https://github.com/kecsi-san/homelab/commit/d95f4e1ad52b95800d1260a7964783849064619b) by Zoltan K).
- give the service a cache directory ([4a09785](https://github.com/kecsi-san/homelab/commit/4a09785eecb6075a831149c28dcad0094f9f9385) by Zoltan K).
- restart opendmarc instead of reloading it ([69faafb](https://github.com/kecsi-san/homelab/commit/69faafbb6049cb8a9f8ce9b066b1e83db6f2b915) by Zoltan K).
- flush handlers after Postfix, Dovecot and Rspamd ([47739e7](https://github.com/kecsi-san/homelab/commit/47739e79412b0098fca610ec541dff26325fb416) by Zoltan K).
- create /etc/opendmarc before the ignore list ([7487346](https://github.com/kecsi-san/homelab/commit/7487346d788d19d675b7573974b961f42ff9a3f2) by Zoltan K).
- remove resolv.conf only when it is a symlink ([0ac6934](https://github.com/kecsi-san/homelab/commit/0ac6934f389a623bb64b5c0702a75e0e51913516) by Zoltan K).
- create /usr/share/xt_geoip, build missing country files ([580c9f9](https://github.com/kecsi-san/homelab/commit/580c9f9c5dcd9d27b3d6906ac9ddd63398357ff3) by Zoltan K).
- enable Debian contrib, geoipupdate is not in main ([37377a4](https://github.com/kecsi-san/homelab/commit/37377a4a778690c4a2c7a19e3eaf17e6952b5d05) by Zoltan K).
- upgrade formulae one by one so progress is visible ([10a755a](https://github.com/kecsi-san/homelab/commit/10a755ae976df88e4752570ed0ded022e96d12b1) by Zoltan K).
- remove stale argocd_helm_values override in local.yml ([6e12e89](https://github.com/kecsi-san/homelab/commit/6e12e89ff730013f2cc102175996adb143a102f1) by Zoltan K).
- stop co-managing argocd-cm/argocd-rbac-cm with Helm ([35f0079](https://github.com/kecsi-san/homelab/commit/35f0079d860220875346b06e06011fb7bc697642) by Zoltan K).
- allow Prometheus to scrape longhorn-manager ([13726ec](https://github.com/kecsi-san/homelab/commit/13726ec92d7c9ef5780973bd576317e39b181c2d) by Zoltan K).
- actually install ArgoCD via the setup_argocd Helm role ([056cd67](https://github.com/kecsi-san/homelab/commit/056cd6767448957be78a812c6e33da920adedb83) by Zoltan K).
- disable Kubespray's own ArgoCD install, root cause of drift ([9482bfb](https://github.com/kecsi-san/homelab/commit/9482bfb939e21857caffcce440f0508accb678d8) by Zoltan K).
- add offline_access scope mapping for OpenCloud refresh tokens ([34a993b](https://github.com/kecsi-san/homelab/commit/34a993b7cd49a37697efd051fefa87834ad093af) by Zoltan K).
- allow OpenCloud desktop client's loopback redirect ([d0ae11c](https://github.com/kecsi-san/homelab/commit/d0ae11c6f8a4496b32c9af760a2fe8a4f2c33fa3) by Zoltan K).
- ServerSideApply for external-secrets' oversized CRDs ([18f911b](https://github.com/kecsi-san/homelab/commit/18f911bb1c5472e9cb0924f5390508e9128b3567) by Zoltan K).
- tolerate nvm's already-current guard on --reinstall-packages-from ([791b7b4](https://github.com/kecsi-san/homelab/commit/791b7b46aa1fe48a329f4b25b9dd2e0d9821852d) by Zoltan K).
- expand postgres PVC 4Gi to 6Gi to clear WAL-full primary outage ([1ffd3e8](https://github.com/kecsi-san/homelab/commit/1ffd3e8491c1553d9fe8b7f8110ec53bcc9aa22d) by Zoltan K).
- grow postgres cluster storage 2Gi -> 4Gi ([edfebef](https://github.com/kecsi-san/homelab/commit/edfebef118245b08f588c942412fb92d68a63d09) by Zoltan K).
- actually upgrade npm itself via nvm install-latest-npm ([cf1e066](https://github.com/kecsi-san/homelab/commit/cf1e06617d94f2588266ec6c2deb419abc5941c6) by Zoltan K).
- use bracket notation for pods JSON items key ([d99038c](https://github.com/kecsi-san/homelab/commit/d99038c3309fccdd3aefd32f750c1f48b27fedd4) by Zoltan K).
- nest moverSecurityContext under spec.restic ([3dd0249](https://github.com/kecsi-san/homelab/commit/3dd0249cc24e2b1055bf6caca7bb83fd68bb20a8) by Zoltan K).
- run VolSync backup mover as uid 1000 to match world file ownership ([5a25c24](https://github.com/kecsi-san/homelab/commit/5a25c24300e43b1070ab2d3960d4c0da0c3db402) by Zoltan K).
- revert LEVEL_NAME to world, alias via PVC symlink ([3bcee07](https://github.com/kecsi-san/homelab/commit/3bcee073748dfb715c40adccd8e978cb0a37da87) by Zoltan K).

### Performance Improvements

- collect PVC-backed pods in one template pass, not a set_fact loop ([c236bec](https://github.com/kecsi-san/homelab/commit/c236bec4bb61fc0bdcd79058070c6f5b920e5173) by Zoltan K).

## [v0.2.0](https://github.com/kecsi-san/homelab/releases/tag/v0.2.0) - 2026-07-31

<small>[Compare with v0.1.0](https://github.com/kecsi-san/homelab/compare/v0.1.0...v0.2.0)</small>

### Features

- open browser links in Windows via explorer.exe, drop Firefox/Thunderbird ([3c877c3](https://github.com/kecsi-san/homelab/commit/3c877c3d8dc1c81bbee6959f22365b4a4b8015a3) by Zoltan K).
- store plaintext passwords in Vault, hash at apply time ([c863db8](https://github.com/kecsi-san/homelab/commit/c863db844d25fee65f7e4b1780ed5d21be103245) by Zoltan K).
- support multiple aliases per mailbox user, per domain ([b9f6153](https://github.com/kecsi-san/homelab/commit/b9f6153a53a770bbfab4adf6aa5a83689562377e) by Zoltan K).
- add acme-dns wildcard cert support ([523b11e](https://github.com/kecsi-san/homelab/commit/523b11e357fd852c5f5ab6c710027b26c73324bd) by Zoltan K).
- finish dotfiles migration -- krew, mc-theme, WSL2 config roles ([1347f11](https://github.com/kecsi-san/homelab/commit/1347f112cef4ff6b4125c49a16261914d701f8f4) by Zoltan K).
- add configure_bash-aliases role, vault-login alias ([114567b](https://github.com/kecsi-san/homelab/commit/114567b63d527b889decd6c422da6d89c4cc3362) by Zoltan K).
- switch git commit signing from GPG to SSH format ([aa1cf7b](https://github.com/kecsi-san/homelab/commit/aa1cf7bf296418e93cba472af74e936432ecd973) by Zoltan K).
- add configure_ssh-client role, Vault-backed ~/.ssh/config ([e64547e](https://github.com/kecsi-san/homelab/commit/e64547e5d036ebd783bdc549e8dfb8e56327ea16) by Zoltan K).
- expose Longhorn via Cloudflare tunnel (WARP path) ([beca000](https://github.com/kecsi-san/homelab/commit/beca000aa6950c77fd73f5f49e01a3272cfb3064) by Zoltan K).
- expose Cilium Hubble UI at hubble.kecskemethy.org ([6e8bff2](https://github.com/kecsi-san/homelab/commit/6e8bff20986ac206b744ba43c37df50140c5f3ad) by Zoltan K).
- add weekly cache-prune CronJob ([83302f8](https://github.com/kecsi-san/homelab/commit/83302f8a8e2b85ae3c934bd9626a6b37f019af73) by Zoltan K).
- throttle mirror sync to 1 per minute ([4874055](https://github.com/kecsi-san/homelab/commit/48740556d8aad3e3f1fc4f42920ef70504ca5200) by Zoltan K).
- enable kubelet graceful node shutdown ([56f2a7e](https://github.com/kecsi-san/homelab/commit/56f2a7e16b00891352013cb31eca17a5efb42785) by Zoltan K).
- bump to v0.15.1, drop favicon sidecar ([29cb341](https://github.com/kecsi-san/homelab/commit/29cb3412a95c6769cefd14a35fa65a38015b45d8) by Zoltan K).
- serve a custom favicon via nginx sidecar ([032c769](https://github.com/kecsi-san/homelab/commit/032c769f0fb6c45fe0ffab0209b5f83f46e7fc50) by Zoltan K).
- implement EC2 edge node cloud-init bootstrap + Vault SSH key ([b1eb82b](https://github.com/kecsi-san/homelab/commit/b1eb82b6a5946904331f48d2c3c8b95658ca9d5e) by Zoltan K).
- add Vault link to k8s dashboard ([8c4edae](https://github.com/kecsi-san/homelab/commit/8c4edaeb8ea612427c5081052f6eafc72aff0b04) by Zoltan K).
- add Phase 6 rebuild instance with 4-volume EBS layout ([40bfc6c](https://github.com/kecsi-san/homelab/commit/40bfc6c8d76d43c07ce5b0f30d4b01d89324c986) by Zoltan K).
- close dotfiles Brewfile gaps, switch Node.js to nvm-managed ([e05dd4b](https://github.com/kecsi-san/homelab/commit/e05dd4be7382ddefa77cc51e3d26af3c83aeb1e3) by Zoltan K).
- add terraform/vault module and Ansible lookup wiring ([6944335](https://github.com/kecsi-san/homelab/commit/6944335cd2ece743788db5f4e839d4159c5fc7e7) by Zoltan K).
- add Vault CLI and VAULT_ADDR export ([a3df946](https://github.com/kecsi-san/homelab/commit/a3df9460324be20a563ab727183f791ddad14bb6) by Zoltan K).
- codify lynis-generated sshd hardening ([1067b11](https://github.com/kecsi-san/homelab/commit/1067b11fb9ae280a3e31bd239895e720228e4280) by Zoltan K).
- migrate SSH Duo MFA to PAM-based auth, add SSM rescue path ([bdc97c5](https://github.com/kecsi-san/homelab/commit/bdc97c59fc646eb7143ed4dda38998bcc97bedbe) by Zoltan K).
- implement role; document data migration from old binary install ([9c5ae73](https://github.com/kecsi-san/homelab/commit/9c5ae733086c9277d2c396bab2e4fb3b5af317cd) by Zoltan K).
- implement role for all 7 vhosts with modern TLS ([5b94744](https://github.com/kecsi-san/homelab/commit/5b94744591efa1e747ee3eb649f4d343676f8934) by Zoltan K).
- implement role with pinned UIDs for safe data migration ([9c5569c](https://github.com/kecsi-san/homelab/commit/9c5569ceae4a4a8f26e1a2483a62bef48ab2a884) by Zoltan K).
- PAM auth model, aliases, bichon placeholder, archive research ([abeb190](https://github.com/kecsi-san/homelab/commit/abeb1900790763c49fa48fd435c6566158973c99) by Zoltan K).
- DANE/TLS hardening, Dovecot 2.4 syntax, full recursive unbound, Rspamd milter wiring ([ed983c3](https://github.com/kecsi-san/homelab/commit/ed983c3458ac124f78d8a21f664cbb30b7ca38d8) by Zoltan K).
- add daily Dovecot FTS index maintenance cron job ([7806796](https://github.com/kecsi-san/homelab/commit/78067962386838e5fe2506345254ca7e137033e8) by Zoltan K).
- add Dovecot FTS via dovecot-fts-xapian ([30d12b0](https://github.com/kecsi-san/homelab/commit/30d12b0c8f7bdcaf61f246c54f15770b70b7b88f) by Zoltan K).
- add setup_unbound role, replace planned dnsmasq (Phase 5) ([0013bd4](https://github.com/kecsi-san/homelab/commit/0013bd466f7f5fb506e3ddde364815e91b2983cd) by Zoltan K).
- add setup_vault role and ec2-vault.yml (Phase 4) ([5723e2f](https://github.com/kecsi-san/homelab/commit/5723e2f4f84aee2c33335ada2ec670e587064d19) by Zoltan K).
- add setup_users role and wire into ec2-core.yml (Phase 3) ([a1b08c3](https://github.com/kecsi-san/homelab/commit/a1b08c36bcdbf91eda3e1b883831134085089138) by Zoltan K).
- add setup_apache2 role and ec2-web.yml (Phase 2) ([d858f39](https://github.com/kecsi-san/homelab/commit/d858f39aefb39dae040b428127fd031a4638cf7f) by Zoltan K).
- complete setup_email-server role (Phase 1) ([14257f6](https://github.com/kecsi-san/homelab/commit/14257f693de2479d25d200b3e988a089e60f246a) by Zoltan K).
- complete Route53 + EC2 SG migration to match live state ([3f0a429](https://github.com/kecsi-san/homelab/commit/3f0a429c48b1d8930c0e38237c370467ca6b3fb4) by Zoltan K).
- modularize aws infra code ([7502f12](https://github.com/kecsi-san/homelab/commit/7502f124a47668f04dc0e4b04be56d520fab5ffd) by Zoltan K).
- Terraform EC2 foundation + Ansible ec2-core + email server role ([bb9a020](https://github.com/kecsi-san/homelab/commit/bb9a0206b682036ce797be0c40f7b3a436d209a4) by Zoltan K).
- auto-cleanup terminated pods via GC threshold + nightly CronJob ([9bc761a](https://github.com/kecsi-san/homelab/commit/9bc761adaf833cea54639f9fe4c3ea8c06462a31) by Zoltan K).
- add storage/argocd/failed-pod badges, fix alert count, restructure README ([0b1cda3](https://github.com/kecsi-san/homelab/commit/0b1cda398d706177184f1e24b2e3f4784e22a411) by Zoltan K).
- add minecraft.kecskemethy.org LAN DNS record ([57d984c](https://github.com/kecsi-san/homelab/commit/57d984c7e724921101a9717bf1b81cfa02a201b5) by Zoltan K).
- add tags for selective execution ([cfe5b6b](https://github.com/kecsi-san/homelab/commit/cfe5b6b89b92c4883347baa2bdc283067d496fc5) by Zoltan K).
- add debug output showing current vs desired DNS record state ([76e9afb](https://github.com/kecsi-san/homelab/commit/76e9afb1498f7207e92ff48306d1ab60edf145a2) by Zoltan K).
- add cloudflare-zone-id.sh helper ([e3a49c7](https://github.com/kecsi-san/homelab/commit/e3a49c75c0e6055fd82f1078b9d3cb29f3c2f628) by Zoltan K).
- rename mikrotik role; add CF DNS management + minecraft record ([038a95d](https://github.com/kecsi-san/homelab/commit/038a95d7c3ffc161c7038cb5b807f055b8b4c76e) by Zoltan K).
- add idempotent NAT rule management to configure_mikrotik-dns role ([dccf861](https://github.com/kecsi-san/homelab/commit/dccf86198dde813b455f531986e8b7b2f9881bc8) by Zoltan K).
- add Minecraft Bedrock server to Apps section ([fa322b7](https://github.com/kecsi-san/homelab/commit/fa322b7c6e7558ed4f163cd6eb70c6f0bd8c9aee) by Zoltan K).
- deploy Forgejo Actions runner ([df4a026](https://github.com/kecsi-san/homelab/commit/df4a026a843981e9cab71f999dc2207c0118388f) by Zoltan K).
- deploy Wiki.js with Authentik OIDC ([6092a10](https://github.com/kecsi-san/homelab/commit/6092a1070aec0efbe0181625397d23733bfb4d4a) by Zoltan K).
- wire ArgoCD OIDC login via Authentik ([6cbb89f](https://github.com/kecsi-san/homelab/commit/6cbb89f114a46e0128909e08795ebb0806692a87) by Zoltan K).
- deploy Bedrock server via ArgoCD GitOps ([0be1064](https://github.com/kecsi-san/homelab/commit/0be10640048101a88e086a37aa11b4436f453f77) by Zoltan K).
- bump app version to v1.13.1 ([1dfb80b](https://github.com/kecsi-san/homelab/commit/1dfb80b1fee4f9deebbb8395aa9f4743611b9bd1) by Zoltan K).
- add Kubernetes cluster widget and enable cluster mode ([67a4b06](https://github.com/kecsi-san/homelab/commit/67a4b068af749e3b7e8918ae09a7ed688b053003) by Zoltan K).
- add Authentik to Platform section ([619d7ef](https://github.com/kecsi-san/homelab/commit/619d7ef771b732014722f9854aa7eb5f3f9743f3) by Zoltan K).
- add Reloader annotation for auto-restart on config change ([2cea159](https://github.com/kecsi-san/homelab/commit/2cea15902a6b168956b7bb2b2c4fce0643c3b578) by Zoltan K).
- add Authentik on k3s and Kromgo on k8s ([8b4c9d4](https://github.com/kecsi-san/homelab/commit/8b4c9d40e960b698160d42768ec171ed9d10d2f9) by Zoltan K).
- replace Outline with Wiki.js in Platform section ([91c0401](https://github.com/kecsi-san/homelab/commit/91c0401629ebb748b7d2498ff0bfc31a27f19b8c) by Zoltan K).
- replace Outline with Wiki.js v2 ([e55f066](https://github.com/kecsi-san/homelab/commit/e55f0669b30bc9153dd0f58ac7c531efda4049c9) by Zoltan K).
- add dashboards + enable metrics for Longhorn/Traefik/ArgoCD ([51058d7](https://github.com/kecsi-san/homelab/commit/51058d7b40d9326011e02b887e748b3e512e1837) by Zoltan K).
- add AlertManager→ntfy webhook bridge ([f14676f](https://github.com/kecsi-san/homelab/commit/f14676f99bc0f69d01f56596ca253a5c09aa3969) by Zoltan K).
- seal Grafana OAuth2 secrets; add PyYAML to uv setup ([a15c556](https://github.com/kecsi-san/homelab/commit/a15c5562fe26e44340be30d6832b4506637f7e5b) by Zoltan K).
- add Grafana to Monitoring section ([27d7459](https://github.com/kecsi-san/homelab/commit/27d745971cc07aeb87a463e966287b40adf8783c) by Zoltan K).
- add kube-prometheus-stack + grafana-operator stack ([f37f6bb](https://github.com/kecsi-san/homelab/commit/f37f6bb2279eeeba35519567d773cd3b024416dc) by Zoltan K).
- switch RBAC to group-based via Authentik homelab-admins group ([2db8d19](https://github.com/kecsi-san/homelab/commit/2db8d195554b5b6300a296b4a1c7fe274afbc465) by Zoltan K).
- add configure_cloudflare-zone role and playbook ([5acdd37](https://github.com/kecsi-san/homelab/commit/5acdd37115bfb92edaca38224c9b3c7c0a66b9ad) by Zoltan K).
- expose SSH via Traefik TCP entrypoint on port 22 ([5539fe4](https://github.com/kecsi-san/homelab/commit/5539fe408ad670e02dcc0de1e4bb6ebac9dda53c) by Zoltan K).
- add Authentik OIDC sign-in ([8c9928f](https://github.com/kecsi-san/homelab/commit/8c9928ffcb3b678eaca8ca2d65bfaab243d5ccbd) by Zoltan K).
- switch to custom Forgejo image + imagePullSecret ([1ab7f9e](https://github.com/kecsi-san/homelab/commit/1ab7f9e05ee751df5f92a896a0a414a4f311b657) by Zoltan K).
- mount Docker socket into job containers ([6cb60be](https://github.com/kecsi-san/homelab/commit/6cb60be5a325836eac65eafc8855a8e59f55c134) by Zoltan K).
- add Backstage to Platform section ([968ac13](https://github.com/kecsi-san/homelab/commit/968ac1302ddb606bea30bcd5d061947e526fb2c3) by Zoltan K).
- initial backstage deployment to k8s ([ee12443](https://github.com/kecsi-san/homelab/commit/ee124434e13a3c3b3a36b9f8d3b2643b7b635050) by Zoltan K).
- deploy Forgejo Actions runner on k8s ([0e391bc](https://github.com/kecsi-san/homelab/commit/0e391bceccd0f0ac0d7ff52815298116e526646e) by Zoltan K).
- replace Docmost with Outline wiki + Authentik OIDC ([afe6e77](https://github.com/kecsi-san/homelab/commit/afe6e77e3357ea777a0a13b98f8c7e151ec8ecaa) by Zoltan K).
- add Docmost to Platform section ([a607bea](https://github.com/kecsi-san/homelab/commit/a607bea65440525bd943a29592c841eeca4a5e8c) by Zoltan K).
- deploy Docmost wiki on k8s ([0a5b00a](https://github.com/kecsi-san/homelab/commit/0a5b00a88cd38da44eb6ffc3f7d07412c4ecaf79) by Zoltan K).
- extend Headlamp OIDC token lifetimes to 24h/30d ([a3fbb6b](https://github.com/kecsi-san/homelab/commit/a3fbb6b694971a81379747617518c49272c527ca) by Zoltan K).
- configure API server OIDC for Headlamp login ([3babf94](https://github.com/kecsi-san/homelab/commit/3babf94b277badf961297ecb6facf7c2c15cac44) by Zoltan K).
- zero-downtime rolling updates ([40592de](https://github.com/kecsi-san/homelab/commit/40592de480fefa196918f29ed47a08c76305f05d) by Zoltan K).
- integrate Authentik OIDC authentication ([43e59bc](https://github.com/kecsi-san/homelab/commit/43e59bc609019f845a4fb44e8e796aa55e56e038) by Zoltan K).
- protect dashboard with Authentik forwardAuth ([565cb9f](https://github.com/kecsi-san/homelab/commit/565cb9ffd073d4be59cbad5a403820edd51eab68) by Zoltan K).
- zero-downtime rolling updates ([3f2225e](https://github.com/kecsi-san/homelab/commit/3f2225e96902ed5b747e37bd74e54a94b9cdf4c9) by Zoltan K).
- protect Longhorn UI with Authentik forwardAuth ([dbb98d7](https://github.com/kecsi-san/homelab/commit/dbb98d7210948c4237d563c910da03d5faa91ca9) by Zoltan K).
- wire Forgejo into Authentik via OAuth2/OIDC ([2ed4b31](https://github.com/kecsi-san/homelab/commit/2ed4b31b970ce823c2b967aff24e585aba0910ad) by Zoltan K).
- add configure_ntp role for WSL2 Debian (Linux only) ([2dd92d5](https://github.com/kecsi-san/homelab/commit/2dd92d5d296053e276e5e5786fe302c644b9d27b) by Zoltan K).
- add configure_ntp role; wire into k8s-nodes.yml ([3d9ce27](https://github.com/kecsi-san/homelab/commit/3d9ce27cc14f1ed2e1b0b8b54cf0eeca1148a383) by Zoltan K).
- add Authentik to Platform section ([a42263e](https://github.com/kecsi-san/homelab/commit/a42263eb9e6b7faf56cbd9f2d3a5e2416fe2d397) by Zoltan K).
- add Authentik IDP stack ([35ab339](https://github.com/kecsi-san/homelab/commit/35ab339532d2b0ecb3805a45e493bffd0301cded) by Zoltan K).
- add CNPG + Forgejo IDP stack ([47f5524](https://github.com/kecsi-san/homelab/commit/47f55244767c087d7faf21716d7a345a54647aa0) by Zoltan K).
- replace Gitea Helm chart with raw manifests ([3c3e963](https://github.com/kecsi-san/homelab/commit/3c3e9638dfd46292678c4a61fa2eb3e6c0dbfb4b) by Zoltan K).
- add GitHub Trending community widget (OSS Insights API) ([8532c36](https://github.com/kecsi-san/homelab/commit/8532c3674efff70e19fb04e583e6414befb052b0) by Zoltan K).
- add CloudNativePG + Forgejo to k8s cluster ([719f045](https://github.com/kecsi-san/homelab/commit/719f045746c5d7c81d164b254eb8aa8757fdaf6b) by Zoltan K).
- add EPAM stock and GitHub trending repos ([bc315cb](https://github.com/kecsi-san/homelab/commit/bc315cb1ea1b1379fa1fdbc0c05ab3724986cb82) by Zoltan K).
- add Glance personal feed dashboard ([9c2cbd8](https://github.com/kecsi-san/homelab/commit/9c2cbd8d104b252f89c2062604f7a6f306b11fb0) by Zoltan K).
- add background image (moon-space-art, scaled to 1920x810) ([01da96c](https://github.com/kecsi-san/homelab/commit/01da96c946476aa559df292fb1cf6f477ab54df0) by Zoltan K).

### Bug Fixes

- pre-correct clock via [boot] command before systemd starts ([07a689b](https://github.com/kecsi-san/homelab/commit/07a689b672b16abd4502bc5b2dbb4e4e434b9439) by Zoltan K).
- close aliases/SAN gaps found vs legacy server ([735c5bc](https://github.com/kecsi-san/homelab/commit/735c5bc617dec94265c9f74dd5e1647ade322df9) by Zoltan K).
- match legacy server's proven SMTPS/DMARC config exactly ([272ccf9](https://github.com/kecsi-san/homelab/commit/272ccf93896ab77b78cdfe6d36bc17334056c21f) by Zoltan K).
- resolve Phase 6 blockers found in legacy-instance audit ([7f402ad](https://github.com/kecsi-san/homelab/commit/7f402ad511c79f4e6e161d2cb13929f4c6383961) by Zoltan K).
- suppress false-positive jinja[invalid] on DKIM TXT chunking ([a38c7ee](https://github.com/kecsi-san/homelab/commit/a38c7ee5e7e8486be76916e96dda0ec66efc5e92) by Zoltan K).
- drop kubespray from lint's collection install, keep it fast ([aee908e](https://github.com/kecsi-san/homelab/commit/aee908e78356ced0f052aa1c422f32b4925250fa) by Zoltan K).
- install collections from requirements.yml in lint workflow ([ee77939](https://github.com/kecsi-san/homelab/commit/ee77939890898ea061a6730277710eb83a8abe93) by Zoltan K).
- make Vault the DKIM value source, fix live Route53 corruption ([3d403e7](https://github.com/kecsi-san/homelab/commit/3d403e796b8e79ef1714873b21080ec45f12813b) by Zoltan K).
- add hubble to extra_hosts for local /etc/hosts ([55d8a7a](https://github.com/kecsi-san/homelab/commit/55d8a7a2f35bb2bd472ca74fa1b7f17236fd1325) by Zoltan K).
- add Authentik ProxyProvider for Hubble UI ([5dd5cd9](https://github.com/kecsi-san/homelab/commit/5dd5cd9e8783a0f6d277fab6915577fc96745b76) by Zoltan K).
- gate Hubble UI behind Authentik SSO ([2721a09](https://github.com/kecsi-san/homelab/commit/2721a09f63a764bd2d6912139863d82235784f79) by Zoltan K).
- pin helm to @3, was unpinned and drifted to v4 ([77c9efa](https://github.com/kecsi-san/homelab/commit/77c9efab68fe2c1c1c3732f837b6b670d4cee1d0) by Zoltan K).
- track letsencrypt-prod ClusterIssuer in git ([7d49f54](https://github.com/kecsi-san/homelab/commit/7d49f548db86ba4519f8c4d3e5fb809f0149b9ae) by Zoltan K).
- add missing letsencrypt-prod ClusterIssuer ([a36b9ee](https://github.com/kecsi-san/homelab/commit/a36b9ee90b3c8a8c499b0ffc54b9d4b6f4709814) by Zoltan K).
- bump PVC 1Gi -> 2Gi to resolve KubePersistentVolumeFillingUp ([fa6d9a7](https://github.com/kecsi-san/homelab/commit/fa6d9a79a5737c27fef6181aaf4322cbcd7d1958) by Zoltan K).
- fix Dovecot 2.4 config issues and tidy certbot ([d077794](https://github.com/kecsi-san/homelab/commit/d077794331ae112182da9ac5b216d475ca9e2381) by Zoltan K).
- remove AIDE from kube nodes ([4fba2b9](https://github.com/kecsi-san/homelab/commit/4fba2b999831716c9f9c40db93d1d08f4b436491) by Zoltan K).
- exclude /backups from AIDE scans ([01bbe8f](https://github.com/kecsi-san/homelab/commit/01bbe8f5400cea4fb239f7f57b897a3a064fd563) by Zoltan K).
- add hvac extra for community.hashi_vault lookups ([0f36421](https://github.com/kecsi-san/homelab/commit/0f3642135b000295dde416b4fe1b2a05ce5eb98a) by Zoltan K).
- shrink PVC 10Gi -> 1Gi, unused/oversized ([8a56867](https://github.com/kecsi-san/homelab/commit/8a56867089013800a964aeb4862da5893d66656e) by Zoltan K).
- codify SILENTREPORTS=yes, applied live earlier this session ([382de87](https://github.com/kecsi-san/homelab/commit/382de87df9100163fe36cca79dd483cd1b14fd17) by Zoltan K).
- exclude kube dynamic storage paths, poll aideinit properly ([ff95615](https://github.com/kecsi-san/homelab/commit/ff95615747eae18164687f780ea38125d7c2c30e) by Zoltan K).
- correct jqPathExpressions syntax for DB_SSL_CA ignore ([a5bdf44](https://github.com/kecsi-san/homelab/commit/a5bdf44ae297d11a14f530e1598005a977ec749e) by Zoltan K).
- ignore DB_SSL_CA empty-string env value drift ([78c9bce](https://github.com/kecsi-san/homelab/commit/78c9bce2d1177b1ea2b27f503437c44b21d04d1e) by Zoltan K).
- ignore deployment.kubernetes.io/revision annotation ([3f801ac](https://github.com/kecsi-san/homelab/commit/3f801acabde2aa94cdb250ad12304e7eaa5d20bf) by Zoltan K).
- remove dead createDb typo from wikijs managed role ([037216d](https://github.com/kecsi-san/homelab/commit/037216d8632bf5d37c8c34958b5b5d07c23bdbd1) by Zoltan K).
- ignore CNPG's reconciliationLoop annotation churn ([ffac236](https://github.com/kecsi-san/homelab/commit/ffac23641cf2356df559cc78d5b305bc81e8c32a) by Zoltan K).
- update Helm repo URL for bitnami-labs -> bitnami org rename ([8edccb9](https://github.com/kecsi-san/homelab/commit/8edccb9fe8ecab514523978ff9a992566ef837ea) by Zoltan K).
- migrate to externalPostgresql values for chart v3.0.0 ([696f4e1](https://github.com/kecsi-san/homelab/commit/696f4e14aeaf90e40c97f0e0b5630a7128038b7a) by Zoltan K).
- replace real family names with generic examples ([48b0a7c](https://github.com/kecsi-san/homelab/commit/48b0a7c57fd6109152113b664b6c6613d1cc21af) by Zoltan K).
- move sensitive EC2 data out of committed aws.yml ([cc7dc1b](https://github.com/kecsi-san/homelab/commit/cc7dc1b5208db6a632673af408ff0c780aa54714) by Zoltan K).
- install Ansible collections into the actual cached path ([8eb8d59](https://github.com/kecsi-san/homelab/commit/8eb8d59bc4ab85e5c5797b4179c07e18c15cf2f9) by Zoltan K).
- install git-lfs, fix templating, wire into local playbooks ([1eb94dc](https://github.com/kecsi-san/homelab/commit/1eb94dc35c6b87f3f4f2e722b42fc916185b3db8) by Zoltan K).
- escape % in dovecot-fts cron job ([4d5d7dd](https://github.com/kecsi-san/homelab/commit/4d5d7ddface8dc4b85fec2f9a174c86eba906d81) by Zoltan K).
- install unbound-anchor package for Debian 13+ ([abff576](https://github.com/kecsi-san/homelab/commit/abff576e5f73d2fe3d0df8fb8f35cb919b1ff68f) by Zoltan K).
- ec2 instance parameter sync ([9ecae12](https://github.com/kecsi-san/homelab/commit/9ecae120cdb0e38a55e846226f7a3ca0643296f8) by Zoltan K).
- align ec2.tf with live state from reverse engineering ([bd5c36e](https://github.com/kecsi-san/homelab/commit/bd5c36ee91a2c50fc37200c75541adb3438f429b) by Zoltan K).
- replace deprecated dynamodb_table with use_lockfile, bump version to ~>1.10 ([c11c9c6](https://github.com/kecsi-san/homelab/commit/c11c9c6312ce47714207e0dec35eb6f4c437fd37) by Zoltan K).
- add name to import_tasks in setup_email-server; add justfile TODO ([7f8e28f](https://github.com/kecsi-san/homelab/commit/7f8e28f76e601261169f525c19ab16d3405312ae) by Zoltan K).
- resolve OutOfSync for volsync, wikijs, cnpg-cluster ([434566c](https://github.com/kecsi-san/homelab/commit/434566c3feac71bb196fff08476472ad29f462c3) by Zoltan K).
- typo in README.md ([744a312](https://github.com/kecsi-san/homelab/commit/744a312fb320ec1298873cba260161d90989280c) by Zoltan K).
- use ALERTS metric for alert count, exclude Watchdog and InfoInhibitor by name ([bb2870b](https://github.com/kecsi-san/homelab/commit/bb2870bddb134c34c281cc8f12fa9cdf79eee5d1) by Zoltan K).
- run aideinit in background to avoid blocking playbook ([baa85f9](https://github.com/kecsi-san/homelab/commit/baa85f970fcd4381b8d638e1cae81be85f8d38f9) by Zoltan K).
- use Jinja2 dict expression for body to preserve int/bool types ([dbd55ba](https://github.com/kecsi-san/homelab/commit/dbd55bae36f3c92c870fdd574e2708bd21bce508) by Zoltan K).
- cast ttl to int and proxied to bool for CF API ([35b2734](https://github.com/kecsi-san/homelab/commit/35b27344acb534a2886634aa3a950ffacdcd8e64) by Zoltan K).
- split DNS and settings tokens; ECH uses cloudflare_settings_token ([88c2bb4](https://github.com/kecsi-san/homelab/commit/88c2bb49af704e3d06b6f02e6f81461eb8408e6a) by Zoltan K).
- check_mode safe on ECH GET task ([241334f](https://github.com/kecsi-san/homelab/commit/241334fa782d3ec001438b19328d3c7e5c70a068) by Zoltan K).
- check_mode safe GET; guard create/update against skipped items ([b9c9541](https://github.com/kecsi-san/homelab/commit/b9c9541f7fec0d1612c6e83cf28693a0968d676d) by Zoltan K).
- tighten Authentik redirect URI to strict with real UUID ([dacc26f](https://github.com/kecsi-san/homelab/commit/dacc26f61a063c1bf2d508a097cdf7830c0c55de) by Zoltan K).
- add app.kubernetes.io/part-of label to oidc secret template ([e2593fc](https://github.com/kecsi-san/homelab/commit/e2593fc71a208f6938880caf5b018db1217eb1ca) by Zoltan K).
- make it public, via cloudflare proxy so we can display badges in GH readme.md ([d4c10c0](https://github.com/kecsi-san/homelab/commit/d4c10c0be68739852724cfc54ed7f544532faedc) by Zoltan K).
- mask openipmi.service on HP iLO nodes ([97db3cd](https://github.com/kecsi-san/homelab/commit/97db3cdc44244441fbbbff1fb7a3b02956a1a72b) by Zoltan K).
- add AIDE and initialize baseline database ([85c7634](https://github.com/kecsi-san/homelab/commit/85c7634befb28e9e8aee38eb081503540fed20c4) by Zoltan K).
- disable kube-rbac-proxy auth on metrics endpoint ([1081550](https://github.com/kecsi-san/homelab/commit/10815504032c1d425ea86ddaed0c94d9e325690a) by Zoltan K).
- ignore ArgoCD tracking label drift on Cluster resource ([b06dd86](https://github.com/kecsi-san/homelab/commit/b06dd861773180f75c67acdceb1bad1cc8cb30c3) by Zoltan K).
- set Recreate rollout strategy for RWO PVC ([ef7b480](https://github.com/kecsi-san/homelab/commit/ef7b480539df47e9fee994e383d300975bf2a120) by Zoltan K).
- resolve NOT FOUND for forgejo and authentik ([9fa0606](https://github.com/kecsi-san/homelab/commit/9fa0606d82e2472cd69471ee48b5c4e8206794a8) by Zoltan K).
- remove invalid openmetrics top-bar widgets; add Kromgo service ([fcbcad2](https://github.com/kecsi-san/homelab/commit/fcbcad2e59ae97904ffe6cae3b8ef779117cbab9) by Zoltan K).
- resolve NOT FOUND status for raw-manifest services ([70d2fc7](https://github.com/kecsi-san/homelab/commit/70d2fc7646782fae7af54e50a12029eafb77bab8) by Zoltan K).
- badges definition update and gallery enabled ([68bd830](https://github.com/kecsi-san/homelab/commit/68bd830552993602964e85517716ca9133759b6d) by Zoltan K).
- switch Kromgo to openmetrics; fix app labels; add k8s widget ([c944c2f](https://github.com/kecsi-san/homelab/commit/c944c2f2fcc8e352b142aa6385c068ae860b47fb) by Zoltan K).
- remove unsupported display:compact from customapi widgets ([dfecaa0](https://github.com/kecsi-san/homelab/commit/dfecaa079b8398e092d584312cf225195cf022bb) by Zoltan K).
- enable Kubernetes cluster mode for widget ([028c6e4](https://github.com/kecsi-san/homelab/commit/028c6e4deeac49775fd4a5c84a06fab98eac6b18) by Zoltan K).
- use internal service URL for Kromgo customapi widgets ([219725c](https://github.com/kecsi-san/homelab/commit/219725c97520fa3966a0efd74c5f1d2032c34543) by Zoltan K).
- add Recreate strategy and hostAlias for Authentik ([42210d7](https://github.com/kecsi-san/homelab/commit/42210d7587ace249433e1922f7aca5895fbdd246) by Zoltan K).
- add hostAlias for authentik.k3s.kecskemethy.org ([5809ed6](https://github.com/kecsi-san/homelab/commit/5809ed6e11efaba8117301599a06585e9088f766) by Zoltan K).
- correct service type path to service.spec.type ([595522f](https://github.com/kecsi-san/homelab/commit/595522f92b8a1404ba2e9a66a830ac37743c67cb) by Zoltan K).
- add retired_hosts_patterns; fix wikijs→wiki domain ([3bf8f66](https://github.com/kecsi-san/homelab/commit/3bf8f669451bda4eaab819da1a6269719b330377) by Zoltan K).
- remove k3s AAAA override; fix Windows hosts and WSL2 extra_hosts ([f310e38](https://github.com/kecsi-san/homelab/commit/f310e38b0e386bdb45fc0fc70be9a97c8e827178) by Zoltan K).
- update Kromgo widget field from result to message ([8129f4c](https://github.com/kecsi-san/homelab/commit/8129f4ced1745be0e349da6f511f65fef5aa9d13) by Zoltan K).
- upgrade to home-operations/kromgo:0.11.1 with correct config format ([5dc78ef](https://github.com/kecsi-san/homelab/commit/5dc78efdd224fb4f349c0454dcad6f82cf202a2f) by Zoltan K).
- restore prometheus_url in config.yaml ([45c313c](https://github.com/kecsi-san/homelab/commit/45c313c8ed1ddd57847a7b894c0f113f4530dfb7) by Zoltan K).
- pass PROMETHEUS_URL as env var; remove from config file ([bb1e22d](https://github.com/kecsi-san/homelab/commit/bb1e22d49a1f0f965e7dcfada50238be41571dc7) by Zoltan K).
- correct config mount path to /kromgo/config.yaml ([2c83d8d](https://github.com/kecsi-san/homelab/commit/2c83d8d44b06a490f687e6df38f0403b815b5995) by Zoltan K).
- correct image to ghcr.io/kashalls/kromgo:0.3.1 ([773a353](https://github.com/kecsi-san/homelab/commit/773a353696d8c85ae6ef86715fda97bb9e0ca50e) by Zoltan K).
- remove debug patches, clean up OIDC login fix ([d30b5e4](https://github.com/kecsi-san/homelab/commit/d30b5e45647076b8f54318906bdbb70b528dfe59) by Zoltan K).
- change Authentik issuer_mode to per_provider ([991e80d](https://github.com/kecsi-san/homelab/commit/991e80d8ba9fa1ab9ab4d4eae7990effa60a52b6) by Zoltan K).
- patch passport-openidconnect session state store ([3f70705](https://github.com/kecsi-san/homelab/commit/3f70705983cbb025d2b6deac9e334ee455e62380) by Zoltan K).
- correct Authentik redirect_uri to Wiki.js UUID-based callback ([b31edf4](https://github.com/kecsi-san/homelab/commit/b31edf44448a6f149c64b2ec74a5bfc4017b5a84) by Zoltan K).
- replace Traefik chart ServiceMonitor with raw one ([82bea88](https://github.com/kecsi-san/homelab/commit/82bea8811d071aff94a7aee82319eb6c42374746) by Zoltan K).
- add traefik-traefik label to metrics service ([19e51ff](https://github.com/kecsi-san/homelab/commit/19e51ff27e26a664c2c4b24472810c3f58533127) by Zoltan K).
- fix dashboards + Traefik metrics service ([ba293a4](https://github.com/kecsi-san/homelab/commit/ba293a47d24cbc924b1b329ebfeae26398c59ad9) by Zoltan K).
- set serviceMonitorSelectorNilUsesHelmValues: false ([543376a](https://github.com/kecsi-san/homelab/commit/543376a1847322b3a4f50a7e9843534700365571) by Zoltan K).
- add Longhorn ServiceMonitor as raw manifest ([94384ca](https://github.com/kecsi-san/homelab/commit/94384ca31d9543bf6d5678acbe430393533bc0e7) by Zoltan K).
- include name label in ntfy alert message body ([44b0d6e](https://github.com/kecsi-san/homelab/commit/44b0d6e287bc633b16e1d407c4d55b8c3e3025bd) by Zoltan K).
- fix non-ASCII x in ntfy title header; add PYTHONUNBUFFERED ([2c243be](https://github.com/kecsi-san/homelab/commit/2c243be4a9f1b8dba82545697eeff00c6be4355b) by Zoltan K).
- use knownTypeFields for terminatingReplicas; add hostNetwork ignore ([927bb7e](https://github.com/kecsi-san/homelab/commit/927bb7eaecf43b00070946b6a7519fd077c99e63) by Zoltan K).
- add Deployment+ReplicaSet to terminatingReplicas ignoreDifferences ([fb488a4](https://github.com/kecsi-san/homelab/commit/fb488a4328e536e73886c17706b8b69139c2b92d) by Zoltan K).
- grant_types for Grafana; global terminatingReplicas ignore ([978bcff](https://github.com/kecsi-san/homelab/commit/978bcffe4e0ac924e5cfd2d137267a2465044490) by Zoltan K).
- add global resource customizations for monitoring.coreos.com ([d011b9b](https://github.com/kecsi-san/homelab/commit/d011b9b8563fa7739d3378f9260014c105154e83) by Zoltan K).
- disable PKCE in Grafana OAuth2 config ([69754cb](https://github.com/kecsi-san/homelab/commit/69754cba3dc9abcc174a215629d5d0f48f8cfce3) by Zoltan K).
- restore ServerSideApply + add CRD ignoreDifferences for KPS ([380f41c](https://github.com/kecsi-san/homelab/commit/380f41c5c74ccdc51b158f9ec59d1d59103ae55f) by Zoltan K).
- add ignoreDifferences for terminatingReplicas on KPS ([efacbd6](https://github.com/kecsi-san/homelab/commit/efacbd650bf02bca0de2aa9fec027049ed563896) by Zoltan K).
- remove ServerSideApply; fix node-exporter port conflict ([9838534](https://github.com/kecsi-san/homelab/commit/9838534bc2c760b16cc8b3c83a5280fe4f5ee168) by Zoltan K).
- bump chart versions to latest available ([574e219](https://github.com/kecsi-san/homelab/commit/574e2199bb50baf29338ee717c84dabe9312f8e8) by Zoltan K).
- move redirections under ports.web.http for chart v40 compatibility ([5ffbfa8](https://github.com/kecsi-san/homelab/commit/5ffbfa81653c57e7daab4f2ce97fdd72e6f20323) by Zoltan K).
- use email as RBAC subject for admin role ([607f794](https://github.com/kecsi-san/homelab/commit/607f79411341cb99ce5b23f3e3338262740615de) by Zoltan K).
- add required label to oidc secret ([910d32d](https://github.com/kecsi-san/homelab/commit/910d32d446ecc3a7e51191f87a0ba0f929b925ca) by Zoltan K).
- set server.url so redirect URI uses https ([6e6cda9](https://github.com/kecsi-san/homelab/commit/6e6cda9a7c9eaed4cce35f7cafd80f23945eaf40) by Zoltan K).
- use per_provider issuer mode in Authentik blueprint ([a711de0](https://github.com/kecsi-san/homelab/commit/a711de03dee89cda26e32d8e9476fb4d21131580) by Zoltan K).
- manage oidc config via raw manifests ([1a908de](https://github.com/kecsi-san/homelab/commit/1a908de931a55f3fa06d692d1b1cf8890ad4a425) by Zoltan K).
- remove scope option, use default OIDC scopes ([d058b42](https://github.com/kecsi-san/homelab/commit/d058b427f05520fb20c79f77876eefc644993ec6) by Zoltan K).
- use emailLocalPartMatchingUserEntityName resolver ([c6d37db](https://github.com/kecsi-san/homelab/commit/c6d37db0b59faa61e6a679d4590741b604e8e791) by Zoltan K).
- add auth.providers to Helm appConfig ([dbabdaf](https://github.com/kecsi-san/homelab/commit/dbabdaf9c450d0177d68bbd3fdcdb56b3e245392) by Zoltan K).
- remove broken kubernetes widget, fix backstage icon ([19abbe2](https://github.com/kecsi-san/homelab/commit/19abbe28c23ec3799c6c8ac05959c78559dfc320) by Zoltan K).
- use Recreate strategy for RWO PVC ([725d7cd](https://github.com/kecsi-san/homelab/commit/725d7cd556a9433ee7aeb2d311279cf9c261c89b) by Zoltan K).
- move OIDC provider config into custom image app-config ([659a0d1](https://github.com/kecsi-san/homelab/commit/659a0d142c3ba4a575c02b813bc06b7e40966152) by Zoltan K).
- use host network + TCP Docker host for job containers ([110981d](https://github.com/kecsi-san/homelab/commit/110981dc7695905e4dadefcbf9d01206434e5b9b) by Zoltan K).
- use schema-based plugin division to avoid createdb permission ([22a26f1](https://github.com/kecsi-san/homelab/commit/22a26f13acef382e396a7465929747877ee93986) by Zoltan K).
- use ::1 for k3s AAAA wildcard, fd42::1 for k8s only ([ad4d29a](https://github.com/kecsi-san/homelab/commit/ad4d29a2b4f9efbbdd06a3abbf923abf997b2750) by Zoltan K).
- use RouterOS type field to distinguish A/AAAA records; migrate ::1 to fd42::1 ([036f20c](https://github.com/kecsi-san/homelab/commit/036f20cdb3a26ba7ceb3d3c59873b53e7f8a50ad) by Zoltan K).
- add wildcard AAAA overrides to block Cloudflare IPv6 on LAN ([3489d8d](https://github.com/kecsi-san/homelab/commit/3489d8d6b2a0f835f087c8502fd6e116f06676ef) by Zoltan K).
- increase memory limit 512Mi → 1Gi to prevent OOMKill ([b01235e](https://github.com/kecsi-san/homelab/commit/b01235eb603f018e8b1767dfa24e161e533bb118) by Zoltan K).
- chmod /data before register to fix PVC permissions ([2646c49](https://github.com/kecsi-san/homelab/commit/2646c49c1396016e5335e6fdf3f938d689f076ac) by Zoltan K).
- set workingDir /data on init container ([af4f3a9](https://github.com/kecsi-san/homelab/commit/af4f3a9aaaaf94267bf0ced55ab85e7519a518f6) by Zoltan K).
- cd /data before register to write .runner to PVC ([894c188](https://github.com/kecsi-san/homelab/commit/894c188a833d5f90e4262caa37a90b298984e2c2) by Zoltan K).
- persist runner data on Longhorn PVC ([f66d8b0](https://github.com/kecsi-san/homelab/commit/f66d8b0a19b045b5690dfc7e60e3605dd2a38482) by Zoltan K).
- use wget to wait for DinD instead of docker CLI ([370071c](https://github.com/kecsi-san/homelab/commit/370071c374823876914a5bf047adefc14733d154) by Zoltan K).
- use tcp://localhost:2375 for DinD socket ([4f7eac3](https://github.com/kecsi-san/homelab/commit/4f7eac36933273a76a952cac7cd2d2a93c40aebb) by Zoltan K).
- use github.com repo URL in ArgoCD app ([146c084](https://github.com/kecsi-san/homelab/commit/146c084efad4fcf0c7a21577b3bdd5d8e3beb756) by Zoltan K).
- use per_provider issuer_mode for Headlamp OIDC ([3e46e9b](https://github.com/kecsi-san/homelab/commit/3e46e9bbcc8ccf2fe23e21486c0f257ee8fa8e46) by Zoltan K).
- disable kubernetesIngress provider ([871528e](https://github.com/kecsi-san/homelab/commit/871528e5acd3466f11e231c046b42db836e8006e) by Zoltan K).
- enable allowCrossNamespace for cross-ns middleware refs ([ae58273](https://github.com/kecsi-san/homelab/commit/ae5827326c47c75b61f67178f99c093fb310e8bc) by Zoltan K).
- use Recreate rollout strategy to avoid LevelDB queue lock ([af6d5e7](https://github.com/kecsi-san/homelab/commit/af6d5e7984222c7994bab8a781f92bfa68b5a4c5) by Zoltan K).
- disable remember-me to prevent silent re-login after sign-out ([952ca98](https://github.com/kecsi-san/homelab/commit/952ca98833b7140c83f9b5b1fd44fbddfb1a8f97) by Zoltan K).
- add invalidation_flow to blueprint, fix job app.ini path ([e9aa67c](https://github.com/kecsi-san/homelab/commit/e9aa67cf9758cc82ed4ba4ed11fb83e698e6b5b0) by Zoltan K).
- switch from ntpd to chrony (Debian 13 removed ntp package) ([47564f8](https://github.com/kecsi-san/homelab/commit/47564f8141a4810ae357c20ed57da006af61e178) by Zoltan K).
- replace bundled Redis with standalone official image ([b3bbf17](https://github.com/kecsi-san/homelab/commit/b3bbf17ac679b9527be7eb23e2f9e3d8b8f54205) by Zoltan K).
- override Redis image registry to registry.bitnami.com ([adfc3d5](https://github.com/kecsi-san/homelab/commit/adfc3d5fe538403c742e18ff1e2d1aed8bcadb84) by Zoltan K).
- add Forgejo to Platform section, fix ArgoCD icon ([807b09a](https://github.com/kecsi-san/homelab/commit/807b09accbad5286d78d45a61c8c460f691d5f8b) by Zoltan K).
- update admin SealedSecret username from admin to kecsi ([746b4cd](https://github.com/kecsi-san/homelab/commit/746b4cd0a1d275b762e43457428e3fbc4ea955ff) by Zoltan K).
- use GITEA__ env vars for config, mount PVC at /var/lib/gitea ([0f30752](https://github.com/kecsi-san/homelab/commit/0f30752be8d92478c96bec91da2748a217014ddd) by Zoltan K).
- split image registry from repository to prevent Gitea chart prepending default registry ([45ad1bd](https://github.com/kecsi-san/homelab/commit/45ad1bdc6fc4eb2980a1f8331f9bd655767fbc97) by Zoltan K).
- reduce postgres PVC size from 10Gi to 2Gi ([24b7aba](https://github.com/kecsi-san/homelab/commit/24b7aba42016be89d2c260ac189fc53c1ebb7590) by Zoltan K).
- add username key to forgejo-db-credentials SealedSecret in postgres ns ([d8ae86a](https://github.com/kecsi-san/homelab/commit/d8ae86a91c696477ec6dc1ea83b5081c4a463df3) by Zoltan K).
- add RespectIgnoreDifferences to fix terminatingReplicas schema error ([ed85c1e](https://github.com/kecsi-san/homelab/commit/ed85c1e9961f8b084d98caf99ddfa9b2e31a29d2) by Zoltan K).
- add ServerSideApply to resolve oversized CRD annotation ([b282989](https://github.com/kecsi-san/homelab/commit/b28298907aa4e13b798d62754525a50bb988e44f) by Zoltan K).
- remove background blur to improve image visibility ([c5913cf](https://github.com/kecsi-san/homelab/commit/c5913cf4ad5c1561f50f46d7ecb27279ba12cbc1) by Zoltan K).
- correct Glance logo URL (docs/logo.png not docs/images/logo.png) ([5529402](https://github.com/kecsi-san/homelab/commit/5529402de6d5836892123c9aca6e5e5faef78fac) by Zoltan K).
- add yamllint disable-line comments to SealedSecret encrypted data ([08657ec](https://github.com/kecsi-san/homelab/commit/08657ecbc20c7816333fcfdd3c62ba933e19663b) by Zoltan K).
- add RespectIgnoreDifferences to fix terminatingReplicas schema error ([62d75c2](https://github.com/kecsi-san/homelab/commit/62d75c252c584932218086936fc41a0c77216344) by Zoltan K).
- correct env format to dict and set Recreate strategy ([184819c](https://github.com/kecsi-san/homelab/commit/184819c7703a25f3bc91c0d6607f64c31db2c1a3) by Zoltan K).
- restore real domain in operational manifests ([3233954](https://github.com/kecsi-san/homelab/commit/32339542cb25c8cd03b7262bb423160c7d47b00d) by Zoltan K).

### Reverts

- make Hubble UI LAN-only again, drop Authentik SSO ([c39306e](https://github.com/kecsi-san/homelab/commit/c39306e106b0a3590872f2a5b495ffdf1858455e) by Zoltan K).
- remove Windows hosts task — DrvFs is read-only from WSL2 ([d3a1867](https://github.com/kecsi-san/homelab/commit/d3a186788f2348a6529e239106e2070f4c1c7c2a) by Zoltan K).

### Code Refactoring

- replace OpenDKIM+SpamAssassin+Postgrey with Rspamd ([5b6992e](https://github.com/kecsi-san/homelab/commit/5b6992ee107362b3e1c13421cd1ea19bb44f2f4d) by Zoltan K).
- switch setup_vault to HashiCorp APT repo ([3407f29](https://github.com/kecsi-san/homelab/commit/3407f291cb206b59536e945c1041255c76338dc0) by Zoltan K).
- switch SG to aws_security_group_rule resources ([f9b06cc](https://github.com/kecsi-san/homelab/commit/f9b06ccad173b53bbe9ca0c8d60e24e98d4905ea) by Zoltan K).
- switch DNS management to community.general.cloudflare_dns ([727174e](https://github.com/kecsi-san/homelab/commit/727174e75970b749a6b8cafcc1150c0573179783) by Zoltan K).

## [v0.1.0](https://github.com/kecsi-san/homelab/releases/tag/v0.1.0) - 2026-05-10

<small>[Compare with first commit](https://github.com/kecsi-san/homelab/compare/c22df6e9f9d59fa012e41442e65b424006cff498...v0.1.0)</small>

### Features

- commit architecture diagram + icons, embed in README and gitops-architecture.md ([93e3531](https://github.com/kecsi-san/homelab/commit/93e35313be79f41c61676895e6abac6a3d8ca37f) by Zoltan K).
- update architecture diagram — reorder nodes cluster, custom icons ([8e05b9f](https://github.com/kecsi-san/homelab/commit/8e05b9fb920d055738093307918db214a1b61de1) by Zoltan K).
- add homelab architecture diagram (Python diagrams) ([0ad500d](https://github.com/kecsi-san/homelab/commit/0ad500d7df0d7b8464575bfbf8b1720eb57fd93b) by Zoltan K).
- add Gmail SMTP for email alerts + wire Gatus email forwarding ([cf33fc6](https://github.com/kecsi-san/homelab/commit/cf33fc6cc98d4c5703c59b3a530d1227e2fca9e6) by Zoltan K).
- fix ArgoCD icon, add Mealie, mark LAN-only services ([d245fba](https://github.com/kecsi-san/homelab/commit/d245fba7f1c51f06f390f07d232c54087e43667c) by Zoltan K).
- restrict to LAN only, remove Cloudflare tunnel annotation ([9587499](https://github.com/kecsi-san/homelab/commit/9587499df4d651522904e7939b4a7687bafd55f1) by Zoltan K).
- route all traffic via Cloudflare Tunnel, drop cert-manager ([1a31d86](https://github.com/kecsi-san/homelab/commit/1a31d868fe7b3154640d1b36ec6d15df05d6870a) by Zoltan K).
- add self-hosted recipe manager ([c941f75](https://github.com/kecsi-san/homelab/commit/c941f7575875d3002917c6bc78fa24a4ee13e0ca) by Zoltan K).
- add restic REST server + ReplicationSources for ntfy and gatus ([ea15275](https://github.com/kecsi-san/homelab/commit/ea152751a2b3cc8291ecd9886e9c06dea11927c1) by Zoltan K).
- add backup.kinet.local → hppd600g6 (192.168.1.52) ([1d6d3c9](https://github.com/kecsi-san/homelab/commit/1d6d3c958aefed4fa987a598316cf48f28e1bdbe) by Zoltan K).
- add NFS backup storage on hppd600g6 ([63a4499](https://github.com/kecsi-san/homelab/commit/63a449924d6d37763313080eda59501eb335a25d) by Zoltan K).
- add VolSync PVC backup operator and Garage S3 storage ([1aae4a9](https://github.com/kecsi-san/homelab/commit/1aae4a9817279d357e1a240cdfb6d58946ec3b28) by Zoltan K).
- enable authentication and lock down access ([789898c](https://github.com/kecsi-san/homelab/commit/789898c05c1e044a31da10472de5700268ee601e) by Zoltan K).
- register wrenix OCI Helm repo before root app bootstrap ([9c69ffb](https://github.com/kecsi-san/homelab/commit/9c69ffb6a47cc268c970f131078712fc7743e038) by Zoltan K).
- add Gatus uptime monitoring and ntfy push notifications ([8127d60](https://github.com/kecsi-san/homelab/commit/8127d609424f4191a7c096188446f93eb2c5f7e7) by Zoltan K).
- add configure_mikrotik-dns role for MikroTik DNS management ([ef7a698](https://github.com/kecsi-san/homelab/commit/ef7a698dcb173a02183e792a8818187e13c972e2) by Zoltan K).
- auto-copy kubeconfig to ~/.kube/k8s.yaml after cluster build ([7b7bfdc](https://github.com/kecsi-san/homelab/commit/7b7bfdc88e6ca5a725079a672e57c5ee59a94e42) by Zoltan K).
- add Traefik dashboard IngressRoute ([7fa4519](https://github.com/kecsi-san/homelab/commit/7fa45193ea2c7fbcb5a18fa6d1e35feec0bcf011) by Zoltan K).
- add k3d port mappings for macOS browser access ([f8c9719](https://github.com/kecsi-san/homelab/commit/f8c9719dd0d30bf0ec36272aff93e8315eaf8da5) by Zoltan K).
- add Reloader and Homepage to k3s cluster ([2c262f9](https://github.com/kecsi-san/homelab/commit/2c262f91d6d42e320ea1a7818e1fca5f734f3a0d) by Zoltan K).
- expose Traefik dashboard via IngressRoute (LAN only) ([0254ef0](https://github.com/kecsi-san/homelab/commit/0254ef053924611572395ab9156bc57ccf91debb) by Zoltan K).
- add Homepage dashboard ([810866c](https://github.com/kecsi-san/homelab/commit/810866c817c549346ace9fb83aa25b34038b4694) by Zoltan K).
- add cloudflared and kind to local-kube.yml ([64da96a](https://github.com/kecsi-san/homelab/commit/64da96a24c6af4056ba377131993c045aea5f53d) by Zoltan K).
- add Reloader for automatic pod restarts on ConfigMap/Secret changes ([fbcacb5](https://github.com/kecsi-san/homelab/commit/fbcacb5873bbbbcb900b314ca4d4f0975bb48e85) by Zoltan K).
- add external-dns with Cloudflare Tunnel target ([009248e](https://github.com/kecsi-san/homelab/commit/009248e5df0dde9b9043522322a0ed95905202ac) by Zoltan K).
- move to *.kecskemethy.org for internet-facing services ([bda71a0](https://github.com/kecsi-san/homelab/commit/bda71a05c3c59e216cfab7de864014b5be813234) by Zoltan K).
- cloudflared tunnel for k8s internet access ([c1f91c8](https://github.com/kecsi-san/homelab/commit/c1f91c8e51151ff78d3ab2587dc5cf03aea12d45) by Zoltan K).
- k3s TLS — cert-manager, wildcard cert, IngressRoutes ([c0cd590](https://github.com/kecsi-san/homelab/commit/c0cd590c4d31d283f70a64d0156a3a3d7220cb29) by Zoltan K).
- cert-manager TLS — wildcard cert for *.k8s.kecskemethy.org ([a185e18](https://github.com/kecsi-san/homelab/commit/a185e18634aa92fe14d0a2df99f8abe67b866889) by Zoltan K).
- wire Traefik LoadBalancer .101 and IngressRoutes for homelab services ([c941bb5](https://github.com/kecsi-san/homelab/commit/c941bb5b2652683178df1d62ea57f70ecf6570e5) by Zoltan K).
- wire ArgoCD GitOps bootstrap into post-k8s.yml ([208d498](https://github.com/kecsi-san/homelab/commit/208d4987bad1efaeb7f493f5d74ed9b4f628fbcb) by Zoltan K).
- add ArgoCD GitOps bootstrap for k3s cluster ([a707fa1](https://github.com/kecsi-san/homelab/commit/a707fa1a733e693517e5ccb9e5dbadf220f8a9b9) by Zoltan K).
- scaffold GitOps directory structure for k8s and k3s clusters ([3862a85](https://github.com/kecsi-san/homelab/commit/3862a85a4dc445b6571aa8bbcbc536a001fc3e1e) by Zoltan K).
- select oh-my-posh theme by OS and hostname in configure_oh-my-posh ([3260193](https://github.com/kecsi-san/homelab/commit/326019393a700c397a36d7c83ee53df0db1e4a7d) by Zoltan K).
- macOS improvements — AppCleaner, profile image, and docker-compose fix ([3d49632](https://github.com/kecsi-san/homelab/commit/3d49632404256d1d4ace654530e29a52ee5bd1ad) by Zoltan K).
- add macOS bash completions for docker, colima, docker-compose ([06c27f2](https://github.com/kecsi-san/homelab/commit/06c27f2cc5174f64f497fb1aeef82f3d081acf8d) by Zoltan K).
- add Colima + Docker CLI tooling for macOS in local-core.yml ([194ee2c](https://github.com/kecsi-san/homelab/commit/194ee2cd36957a2a98d2590fe3895ef6dcff6a3f) by Zoltan K).
- add GitHub CLI (gh) to local-dev.yml ([5e82b3b](https://github.com/kecsi-san/homelab/commit/5e82b3b135d2a909467c4207777e31c7e0cfeb73) by Zoltan K).
- install Firefox and Thunderbird on both Linux and macOS ([f809846](https://github.com/kecsi-san/homelab/commit/f8098464656e1aa1815bdf97112fd5f2741463ac) by Zoltan K).
- add setup_headlamp to post-k3s.yml ([0e24035](https://github.com/kecsi-san/homelab/commit/0e24035c3613c0a083dbeadc6413861a16970a16) by Zoltan K).
- add kubeseal + full bash completion to setup_kube-extra ([e649289](https://github.com/kecsi-san/homelab/commit/e64928921311791e107867abbd3fd0ff7969e2cf) by Zoltan K).
- auto-activate devops venv in ~/.bashrc from setup_python-uv ([d2205cb](https://github.com/kecsi-san/homelab/commit/d2205cbf052a78f6a2eabf41971b81ff24893275) by Zoltan K).
- add setup_headlamp role ([8c79822](https://github.com/kecsi-san/homelab/commit/8c798220f3fe54e4e44933b8b4a2b63adcad31e8) by Zoltan K).
- add setup_sealed-secrets role ([7e08930](https://github.com/kecsi-san/homelab/commit/7e08930e5c584a600372c2299a355c5512696ce6) by Zoltan K).
- add setup_traefik role and post-k3s.yml playbook ([65ea91c](https://github.com/kecsi-san/homelab/commit/65ea91c61f803f4a78d7cb48f97a9ee7444b6436) by Zoltan K).
- make network and security tools optionally toggleable in local.yml ([854f69b](https://github.com/kecsi-san/homelab/commit/854f69b571184512947e6e91877e7e6dd253bc6c) by Zoltan K).
- add upgrade-local.yml playbook for localhost upgrades ([6521c28](https://github.com/kecsi-san/homelab/commit/6521c281c71ac99a01405f0a1c0a3819af6621ad) by Zoltan K).
- add ansible-lint, yamllint, pre-commit hooks and GitHub Actions CI ([1cc8ec1](https://github.com/kecsi-san/homelab/commit/1cc8ec1777eb87d245648bf12c97a0fcf9ddafa6) by Zoltan K).
- compact timestamp format in profile_tasks output ([92881d1](https://github.com/kecsi-san/homelab/commit/92881d1e1d5c681c4a0fd2a8159cc4d4a8c5fd0f) by Zoltan K).
- enable profile_tasks and timer callbacks for timestamped output ([f267217](https://github.com/kecsi-san/homelab/commit/f2672178a9d1c323e518e9b70c873642db59abd6) by Zoltan K).
- add setup_k3s role and k3s/reset-k3s playbooks ([b8bdde3](https://github.com/kecsi-san/homelab/commit/b8bdde37a8f759ffd90cea684092b952dbb658aa) by Zoltan K).
- disable azure and gcp cloud tools by default ([2cc308f](https://github.com/kecsi-san/homelab/commit/2cc308f97c7b6f08ba0088e9bd87e285dc7d009b) by Zoltan K).
- implement go, nodejs, rust dev tooling roles ([5110547](https://github.com/kecsi-san/homelab/commit/511054700c666b4b479e30743605757948558365) by Zoltan K).
- implement setup_cloud-gcp role ([b8d3342](https://github.com/kecsi-san/homelab/commit/b8d3342ac6acb9d2e99b3b34f29604a9afb79ada) by Zoltan K).
- implement setup_cloud-azure role ([b8a7ce3](https://github.com/kecsi-san/homelab/commit/b8a7ce30c686fb8bc7a9c2129ca8f5bfe5602287) by Zoltan K).
- add optional AWS tools (okta-aws-cli, eksctl, aws-vault) ([2dea623](https://github.com/kecsi-san/homelab/commit/2dea6230c6aba46a0ff3d94cd8316a72d75fb947) by Zoltan K).
- implement setup_cloud-aws role ([b52c4a4](https://github.com/kecsi-san/homelab/commit/b52c4a4fc623572d9495a06d43a791e1d890e736) by Zoltan K).
- add task-level vars and enabled flags to k8s-nodes.yml ([2e1ca4e](https://github.com/kecsi-san/homelab/commit/2e1ca4e21e17d3679f7b3fa224cc349567eb9d9c) by Zoltan K).
- add enabled flags to setup_iac-terraform and setup_iac-extra ([4949b93](https://github.com/kecsi-san/homelab/commit/4949b93c9360cd1f383cba33c2913fa275b1412b) by Zoltan K).
- add vscode_enabled flag, disable by default in local.yml ([bce42e3](https://github.com/kecsi-san/homelab/commit/bce42e3593ca656c14b2e9e257742fd298835e6a) by Zoltan K).
- add just command runner to brew_base_packages ([4caf0f3](https://github.com/kecsi-san/homelab/commit/4caf0f32502f95eeff203c1f77ba7664e30c5d4b) by Zoltan K).
- pin uv tool installs to python_version ([0578c9b](https://github.com/kecsi-san/homelab/commit/0578c9bcade5a8fcfb6b386a53d92fc445f6579c) by Zoltan K).
- add commitizen, jupyter, mypy, pytest, ruff to uv_tools ([90547dd](https://github.com/kecsi-san/homelab/commit/90547dd624fea4994fdfcf6b69b325d9d800e20d) by Zoltan K).
- guard Linux-only tasks with ansible_system == 'Linux' ([c1c3437](https://github.com/kecsi-san/homelab/commit/c1c34378562afea7c6c9458f5557380c0e296a96) by Zoltan K).
- skip configure_sudo on non-Linux systems ([12e3217](https://github.com/kecsi-san/homelab/commit/12e32175ebf99d7cdf55f83f1fec3bb38f747813) by Zoltan K).
- add install_nerd_fonts to local.yml with full font vars ([690baab](https://github.com/kecsi-san/homelab/commit/690baab7b635165496ee014e32c1458227004620) by Zoltan K).
- centralise all role variables in local.yml vars block ([7272b00](https://github.com/kecsi-san/homelab/commit/7272b00d03e9ee85b3f2d8d95a8be5843a51dbbb) by Zoltan K).
- refactor install_nerd_fonts to support 51 fonts via nerd_fonts dict ([eaf9980](https://github.com/kecsi-san/homelab/commit/eaf9980d1a9e891a44edcb24097e89940a27289b) by Zoltan K).
- add 11 optional apt repos to setup_apt_repos ([ba5c741](https://github.com/kecsi-san/homelab/commit/ba5c7416faf7123db064d15740479e943dacc319) by Zoltan K).
- implement setup_security-tools role ([252abd7](https://github.com/kecsi-san/homelab/commit/252abd71a1b82fb764590b86a65abc4ee85e073f) by Zoltan K).
- implement setup_apt_repos role with Docker CE ([2e5fbc4](https://github.com/kecsi-san/homelab/commit/2e5fbc49a940c336288472465df299920c8b241c) by Zoltan K).
- add argocd and flux CLI to setup_kube-extra with bash completions ([503514e](https://github.com/kecsi-san/homelab/commit/503514e40beb67179a7dbfd7fd044e16136e1313) by Zoltan K).
- implement setup_vscode role ([1dc294f](https://github.com/kecsi-san/homelab/commit/1dc294fc657df67931bf806900fa41b8021d4d7a) by Zoltan K).
- add terragrunt, tfupdate, terrascan to setup_iac-terraform ([cc7bc01](https://github.com/kecsi-san/homelab/commit/cc7bc017b2b71194278578cb1dc52054ae0b58e0) by Zoltan K).
- implement setup_iac-terraform role ([3f55208](https://github.com/kecsi-san/homelab/commit/3f552089edf8d6ade2d82030bc0087be06c243e6) by Zoltan K).
- add setup_kube-extra to site.yml ([5a66be9](https://github.com/kecsi-san/homelab/commit/5a66be9035526eab7140104dbade05a48cbac159) by Zoltan K).
- implement setup_kube-extra role ([b91bc6d](https://github.com/kecsi-san/homelab/commit/b91bc6d6b80902aa6030b56bb78c3afaf4f88c62) by Zoltan K).
- implement upgrade_python-uv role ([5c16c01](https://github.com/kecsi-san/homelab/commit/5c16c01fae0d6b1eb67ccfbbc5251f8f3f190f65) by Zoltan K).
- implement upgrade_brew role ([21f21af](https://github.com/kecsi-san/homelab/commit/21f21af48ed977033da592e7d8e03434b9544706) by Zoltan K).
- implement setup_python-uv role ([a466355](https://github.com/kecsi-san/homelab/commit/a466355bd88ccebbfc6f380567616f9de9d0d68d) by Zoltan K).
- add pre-k8s.yml playbook and wire setup_etckeeper ([6965536](https://github.com/kecsi-san/homelab/commit/69655362d64503cd42783e67d7b4dfb9e9492b29) by Zoltan K).
- wire setup_kube-extra into post-k8s.yml ([dd5c731](https://github.com/kecsi-san/homelab/commit/dd5c7312b7697663d3f286598e085356176244bb) by Zoltan K).
- wire report_done into site.yml and local.yml as final task ([c9f5c77](https://github.com/kecsi-san/homelab/commit/c9f5c77cc9cc9c92bbfdeae30c14eda069b315fc) by Zoltan K).
- add role naming standard to ROLES.md and role_template scaffold ([c0ab0de](https://github.com/kecsi-san/homelab/commit/c0ab0deb896236af0bdf929aaf93b584e709886e) by Zoltan K).
- implement upload_fav_bgimages role ([aa33771](https://github.com/kecsi-san/homelab/commit/aa337718d847c82773ef10fa6d83024701c5d205) by Zoltan K).
- initial Ansible automation for developer and Kubernetes environments ([c22df6e](https://github.com/kecsi-san/homelab/commit/c22df6e9f9d59fa012e41442e65b424006cff498) by Zoltan K).

### Bug Fixes

- push Headlamp label below icon with leading newlines ([74f2842](https://github.com/kecsi-san/homelab/commit/74f2842fb81182f3e78303be839ebfe78cc2bae3) by Zoltan K).
- resize headlamp icon to 85% (350x435) by resizing the PNG ([70b24fe](https://github.com/kecsi-san/homelab/commit/70b24fe5cced7ed903ec75ffc8ce93a00237910e) by Zoltan K).
- scale Headlamp icon to 85% ([4578161](https://github.com/kecsi-san/homelab/commit/4578161beb369e8231293c2ed22444183558998e) by Zoltan K).
- move GitHub node to right side of diagram ([9bc1926](https://github.com/kecsi-san/homelab/commit/9bc1926613ce27a0653b673d5aac472be8971635) by Zoltan K).
- fix custom icon path + force Nodes cluster above sub-clusters ([e1e3225](https://github.com/kecsi-san/homelab/commit/e1e3225610bfdf7dc944e7797bfb24a0587c900f) by Zoltan K).
- add dataLocality best-effort + WaitForFirstConsumer ([409962e](https://github.com/kecsi-san/homelab/commit/409962eb7899537d1d25604090511bb1ce0ea317) by Zoltan K).
- replace k8s subdomain wildcard with domain-level wildcard ([b8eb302](https://github.com/kecsi-san/homelab/commit/b8eb30287979f794ff7a8e440c0e9dce87eb2b7e) by Zoltan K).
- capitalize handler names to satisfy name[casing] rule ([5f8a9ef](https://github.com/kecsi-san/homelab/commit/5f8a9ef3c4478fc799101c1caef1915cd6d370a0) by Zoltan K).
- replace wildcard cert with per-service certs, remove idleTimeout ([ff18cc0](https://github.com/kecsi-san/homelab/commit/ff18cc05b46dfdc88cc3b5eddaff6cfdc3fd6cee) by Zoltan K).
- rename kubeconfig context to admin@k3s automatically ([5a2dded](https://github.com/kecsi-san/homelab/commit/5a2dded981b747cebe1703b8fc65028bef579caa) by Zoltan K).
- rename kubeconfig context to admin@k8s automatically ([5850838](https://github.com/kecsi-san/homelab/commit/58508381f9450153b10431588d1f802999a6f868) by Zoltan K).
- switch copyMethod from Snapshot to Clone ([b1bb88b](https://github.com/kecsi-san/homelab/commit/b1bb88b777e3054218557401bea1f4927cdc4960) by Zoltan K).
- regenerate restic sealed secrets cleanly (no manual copy-paste) ([2a37a57](https://github.com/kecsi-san/homelab/commit/2a37a57656c08fce1413519ef97218fe507d2806) by Zoltan K).
- reseal restic secrets against k8s cluster (not k3s) ([66cb368](https://github.com/kecsi-san/homelab/commit/66cb36843f460c686ed16ee0515cd1de7a8e92c4) by Zoltan K).
- add librouteros to ansible-core extras; use --force on install ([fb76fe7](https://github.com/kecsi-san/homelab/commit/fb76fe76b285e285b7d18c7efe7e0c4a63a30aed) by Zoltan K).
- rename backup.kinet.local → backups.kinet.local ([05c6e6e](https://github.com/kecsi-san/homelab/commit/05c6e6efa8d899356b8f67c4fb99093a5eb44fb3) by Zoltan K).
- disable HTTP/2 to prevent Firefox H2 connection coalescing ([051c671](https://github.com/kecsi-san/homelab/commit/051c671a8e9ad62c4eb10f6e9316099190e35648) by Zoltan K).
- remove ServerSideApply to use lenient diff path ([9cd50e4](https://github.com/kecsi-san/homelab/commit/9cd50e41a5fc2eb7fd7c178b9699c786734ad8e7) by Zoltan K).
- ignore terminatingReplicas field missing from ArgoCD schema ([a723089](https://github.com/kecsi-san/homelab/commit/a7230897221dad3637618e256817de43b4fc11a0) by Zoltan K).
- use strategy.type Recreate for RWO PVC compatibility ([c4315b4](https://github.com/kecsi-san/homelab/commit/c4315b4573fcce0337910a8d08a3f137ea17ec43) by Zoltan K).
- add explicit command entrypoint for garage binary ([79f7160](https://github.com/kecsi-san/homelab/commit/79f716090544144b766556bae8c351fc3103c89f) by Zoltan K).
- correct garage config path, volsync CRD schema, gatus recreate strategy ([669ad2f](https://github.com/kecsi-san/homelab/commit/669ad2fa72cbf2a80551cb5a4d1465af272c22df) by Zoltan K).
- set 20s idle connection timeout to prevent stale H2 connections ([21db195](https://github.com/kecsi-san/homelab/commit/21db195607bc9cf4a41a1454dd8ee1dab408e528) by Zoltan K).
- patch insecure mode in post-k8s.yml after Kubespray install ([a95ac2d](https://github.com/kecsi-san/homelab/commit/a95ac2d3d712d8a4e453008840c70afb4a3d8e78) by Zoltan K).
- disable pre-upgrade hook for ArgoCD fresh install ([a26033f](https://github.com/kecsi-san/homelab/commit/a26033f38a56318bf4d22f77e65566220abee311) by Zoltan K).
- fix Cilium CNI for reliable automated cluster rebuild ([2c5b3a2](https://github.com/kecsi-san/homelab/commit/2c5b3a208c3e721f74ede8febd8dc71127dd730b) by Zoltan K).
- fix mikrotik-dns playbook and role for first-run reliability ([fd47d2b](https://github.com/kecsi-san/homelab/commit/fd47d2b31515a9038f5259a67e7040fd988a03e1) by Zoltan K).
- use cluster.local as internal DNS domain ([6ac27a4](https://github.com/kecsi-san/homelab/commit/6ac27a44c0cb0518c8ad62511681ac7adae81321) by Zoltan K).
- remove hardcoded email from ClusterIssuer manifests ([df4b226](https://github.com/kecsi-san/homelab/commit/df4b226c1b766b804dfe6fca3d100117a27901ae) by Zoltan K).
- add netaddr to ansible-core tool extras (required by Kubespray) ([0e4a1bf](https://github.com/kecsi-san/homelab/commit/0e4a1bf3d54de90a968921888e0fe7921756e397) by Zoltan K).
- add ~/.local/bin to PATH via blockinfile instead of update-shell ([94001a6](https://github.com/kecsi-san/homelab/commit/94001a6929b7b29ef7ab0cca3ad4e7555f4d7cfd) by Zoltan K).
- run uv tool update-shell to add ~/.local/bin to PATH ([f7777b3](https://github.com/kecsi-san/homelab/commit/f7777b3cdc72b69080fb0774754b94345fe0704e) by Zoltan K).
- install ansible-core instead of ansible meta-package ([ee6db96](https://github.com/kecsi-san/homelab/commit/ee6db96db95fbc49c7355a500212fbc45ab17af2) by Zoltan K).
- pin ansible to >=11,<12 for Kubespray 2.31 compatibility ([18e0b9a](https://github.com/kecsi-san/homelab/commit/18e0b9af5f3a96eb0184a28fea2e30e2913d020d) by Zoltan K).
- run Traefik as root for privileged port binding on WSL2 ([395d557](https://github.com/kecsi-san/homelab/commit/395d5578660fbdc19d9fb141c348b39f322c7a85) by Zoltan K).
- use Recreate strategy for Traefik with hostNetwork ([75ca7da](https://github.com/kecsi-san/homelab/commit/75ca7da6085deeecb6b17fb6e5841ee4020dced9) by Zoltan K).
- bind Traefik to ports 80/443 with NET_BIND_SERVICE for hostNetwork ([655540c](https://github.com/kecsi-san/homelab/commit/655540ca0f0cca088897e0f2788845f66cba4dd7) by Zoltan K).
- change Traefik metrics port to 9101 (9100 taken by node-exporter) ([e7b7a76](https://github.com/kecsi-san/homelab/commit/e7b7a7687ba2c8c958f6b5566fe94da744bfcb5d) by Zoltan K).
- correct hostNetwork to top-level key in Traefik values ([1c0096d](https://github.com/kecsi-san/homelab/commit/1c0096d7a36c71a0755c2e9cc3d6a3eec82ec6e6) by Zoltan K).
- use hostNetwork+ClusterIP for Traefik on WSL2 mirrored mode ([d1190d7](https://github.com/kecsi-san/homelab/commit/d1190d7106f4a13b7abc714f837372d4ecad5b17) by Zoltan K).
- add hostPort to Traefik for WSL2 mirrored mode ([02094da](https://github.com/kecsi-san/homelab/commit/02094da95b33c2a65715a72c07e52091bb47b4a4) by Zoltan K).
- pass RENOVATE_REPOSITORIES so self-hosted Renovate finds the repo ([065b32e](https://github.com/kecsi-san/homelab/commit/065b32e975b77b7a4e074a3d511523443d85174f) by Zoltan K).
- pin renovatebot/github-action to v46.1.13 (no major tags published) ([4550107](https://github.com/kecsi-san/homelab/commit/4550107e69c25bfe4c6b3d3765067468914f211a) by Zoltan K).
- correct renovatebot/github-action version to v46 ([807528c](https://github.com/kecsi-san/homelab/commit/807528cc0ff696567d7e9c4257a0c4b2f73d459e) by Zoltan K).
- correct Traefik dashboard URL in Homepage to include /dashboard/ path ([9824a62](https://github.com/kecsi-san/homelab/commit/9824a62217e703160cdf75f27ec0380dec961119) by Zoltan K).
- set HOMEPAGE_ALLOWED_HOSTS env var for host validation ([e516428](https://github.com/kecsi-san/homelab/commit/e51642880ce48daa015030c5668f72b7a146382c) by Zoltan K).
- allow homepage.kecskemethy.org in Homepage host validation ([6c18ab2](https://github.com/kecsi-san/homelab/commit/6c18ab294932fdb351c3c57dfb8687dd8a69e170) by Zoltan K).
- disable HTTP/3 on k8s Traefik — kube-vip LB is TCP-only, QUIC/UDP fails ([3a66ee8](https://github.com/kecsi-san/homelab/commit/3a66ee85dd8b5196bf1209855dfa9328ecfd1fcf) by Zoltan K).
- cloudflared metrics on 0.0.0.0 so liveness probe can reach it ([c011349](https://github.com/kecsi-san/homelab/commit/c011349c154fc4f0962c11b5e546ad5a75e7a62c) by Zoltan K).
- update Traefik redirect syntax for chart v34 ([39381bf](https://github.com/kecsi-san/homelab/commit/39381bfad01fe2e415e87f36cef5fc7ca8451788) by Zoltan K).
- remove apex domain from wildcard cert — wildcard is sufficient ([539fe25](https://github.com/kecsi-san/homelab/commit/539fe2545ccf61361211757c06acd9d858cbb689) by Zoltan K).
- skip ansible-lint when vault password is unavailable (Dependabot) ([6171d8a](https://github.com/kecsi-san/homelab/commit/6171d8a09aae80ca9c971534a89f24f60bab77b3) by Zoltan K).
- break long line in configure_oh-my-posh theme selection ([43edd7b](https://github.com/kecsi-san/homelab/commit/43edd7b700f2e496a143ca1d5b90c47d15c3302e) by Zoltan K).
- resolve ansible-lint key-order and name-casing violations ([a4925fe](https://github.com/kecsi-san/homelab/commit/a4925fea70c9c860d1bd7fcab5cfcadb7fb26357) by Zoltan K).
- resolve macOS interpreter and uv upgrade path issues ([d73ba8d](https://github.com/kecsi-san/homelab/commit/d73ba8de1866b0260bfed949d2365ad72a365911) by Zoltan K).
- skip pip install task when uv_pip_packages is empty ([fd1632d](https://github.com/kecsi-san/homelab/commit/fd1632d61f1d270c66cabb541428f9e8f04d48ff) by Zoltan K).
- handler for sshd reload and serial upgrade ([18c6a2b](https://github.com/kecsi-san/homelab/commit/18c6a2b4ded7c1c093bcd6858a212a4608b1aa5e) by Zoltan K).
- make kubeseal completion non-fatal when controller is unreachable ([4282a6f](https://github.com/kecsi-san/homelab/commit/4282a6fcbf691437ba087400e0bdebeb67d9345b) by Zoltan K).
- replace helm_plugin module with command for helm-diff install ([d2ef92b](https://github.com/kecsi-san/homelab/commit/d2ef92b1865c3f105930b0b4905f4d6be148e775) by Zoltan K).
- resolve helm-diff missing and Python interpreter warnings ([7e73bdd](https://github.com/kecsi-san/homelab/commit/7e73bddad43ac9174aa4a3bedf1cfc87a838a0d0) by Zoltan K).
- update ansible-lint exclusions for renamed kubespray playbooks ([68387fb](https://github.com/kecsi-san/homelab/commit/68387fb311e49f4586fa2e9ca402ac45adfcf939) by Zoltan K).
- remove committed profile image and make it user-provided ([2ac9145](https://github.com/kecsi-san/homelab/commit/2ac9145d5405acdd5f9a2095c2f293af1a3ec659) by Zoltan K).
- make roles cross-platform (Linux + macOS) ([8538b75](https://github.com/kecsi-san/homelab/commit/8538b754cf3989ca30ee13910abaf8e07b50fd7c) by Zoltan K).
- add vault password file creation in CI ([886d91c](https://github.com/kecsi-san/homelab/commit/886d91cc3801da8abc4428fee0575d5f645034c6) by Zoltan K).
- exclude .venv from yamllint and fix collections_path for CI ([be52435](https://github.com/kecsi-san/homelab/commit/be52435f67b91e53f15b8299cfe3d41347d86a32) by Zoltan K).
- resolve all ansible-lint and yamllint violations ([ff13f13](https://github.com/kecsi-san/homelab/commit/ff13f134291d4e36c874080413bd24d64b1c654d) by Zoltan K).
- restore DOCUMENTATION block in profile_tasks callback override ([a466d22](https://github.com/kecsi-san/homelab/commit/a466d225c42a9695ffbb7abe11495039266f6a6a) by Zoltan K).
- use K3S_KUBECONFIG_MODE=644 to avoid become for kubeconfig copy ([ea0fdac](https://github.com/kecsi-san/homelab/commit/ea0fdacd961d4d1ab3ad14eacb41b4adbbaefa00) by Zoltan K).
- restore remote_src: true on k3s kubeconfig copy task ([3e33526](https://github.com/kecsi-san/homelab/commit/3e33526956d1635ea51b9c41c7d7a8f439cfd0ba) by Zoltan K).
- remote_src param remove from setup_k3s role ([ac3ac62](https://github.com/kecsi-san/homelab/commit/ac3ac6204fc3b794937e27245f59dd48e6ae6bc2) by Zoltan K).
- replace embedded Jinja templates in lookup with ~ concatenation ([fdc32ee](https://github.com/kecsi-san/homelab/commit/fdc32ee0ade15d3707f6e6d7f0a7356e1b344ec8) by Zoltan K).
- remove duplicate python_version var second occasion from setup_python-uv role ([3197a5c](https://github.com/kecsi-san/homelab/commit/3197a5c673f7e584ac0cb2bbe8b3baa1813f3344) by Zoltan K).
- hard code uv python venv version to 3.12 ([5fa6490](https://github.com/kecsi-san/homelab/commit/5fa64908ada66b69416449749538bba302f4b6b0) by Zoltan K).
- remove aspose-diagram packages — require jpype1 which needs g++-12 ([ab22c95](https://github.com/kecsi-san/homelab/commit/ab22c95f03deba690b41dcc1c1e822cd4d27b9b4) by Zoltan K).
- remove dot2mmd — not found in PyPI registry ([379ccf8](https://github.com/kecsi-san/homelab/commit/379ccf88d8cca970488bdf3bd16da2f9d6c497d0) by Zoltan K).
- move all inline comments to their own lines in .gitignore ([cecd5b8](https://github.com/kecsi-san/homelab/commit/cecd5b8bcfb5189468eabd980c80da110f702f39) by Zoltan K).
- remove diagraform — not found in PyPI registry ([01b4858](https://github.com/kecsi-san/homelab/commit/01b485837f61c402ed6c51b6941c1d23fb75c542) by Zoltan K).
- use lookup('env', 'HOME') for uv venv path ([594253a](https://github.com/kecsi-san/homelab/commit/594253aba38f1c7d2341903b6626b2f670cdc6cf) by Zoltan K).
- install mkdocs (not mkdocs-material) as uv tool ([60801d9](https://github.com/kecsi-san/homelab/commit/60801d9bee5c5fdd3dd00e9f309e9758b3401342) by Zoltan K).
- switch playbooks from roles: to import_role for correct tag filtering ([4076d92](https://github.com/kecsi-san/homelab/commit/4076d922f9927af7f4e9a27180fba9a9056878c5) by Zoltan K).

### Reverts

- restore cert-manager + per-service LE certs, MikroTik wildcard DNS ([1b8e61b](https://github.com/kecsi-san/homelab/commit/1b8e61b11746b20422dbd46ddc8a7df4be794061) by Zoltan K).
- remove http/1.1-only ALPN — breaks Firefox TLS session resumption ([90777fc](https://github.com/kecsi-san/homelab/commit/90777fc3b3eb52396bfe3bffe41d89bfcb65a57d) by Zoltan K).
- remove setup_kube-extra from site.yml — already in post-k8s.yml ([791630c](https://github.com/kecsi-san/homelab/commit/791630c51132c41a4b70e85559463b4b8d0d8301) by Zoltan K).

### Code Refactoring

- replace OCI Helm chart with raw manifests ([04af7f0](https://github.com/kecsi-san/homelab/commit/04af7f0db8a6242e6676b023c3d122f7f5fd3e12) by Zoltan K).
- rename gitops/ to kube-gitops/ and fix Dependabot vault error ([0b7dfb1](https://github.com/kecsi-san/homelab/commit/0b7dfb114d2651644da559054986db079ca3ca8a) by Zoltan K).
- rename kubeconfig k8s-kinet-local.yaml → k8s.yaml ([c900e04](https://github.com/kecsi-san/homelab/commit/c900e04dde152f16da974689aeb6fa95d51f2acf) by Zoltan K).
- rename firefox_packages to mozilla_packages in setup_apt_repos ([3dff120](https://github.com/kecsi-san/homelab/commit/3dff1203ba951c2bd0deeb6487954c8542aaea23) by Zoltan K).
- move trivy from local-cloud.yml to local-security.yml ([b60615a](https://github.com/kecsi-san/homelab/commit/b60615aa31d7051754fda70a793569d67defcd4a) by Zoltan K).
- move checkov from local-core.yml to local-security.yml ([9758622](https://github.com/kecsi-san/homelab/commit/9758622656b410aa27459bb17de68e4baa39cee0) by Zoltan K).
- rename local.yml to local-core.yml, extract local-kube.yml ([dfa0bd6](https://github.com/kecsi-san/homelab/commit/dfa0bd6919ac03e03906f124fa6164bf6c09f213) by Zoltan K).
- move helm-diff install from setup_traefik to setup_kube-extra ([7610d9b](https://github.com/kecsi-san/homelab/commit/7610d9b78166e56686f36fa4dc7f74bfe5caccb8) by Zoltan K).
- rename kubespray playbooks to k8s for tool-agnostic naming ([5c6fa7e](https://github.com/kecsi-san/homelab/commit/5c6fa7e06b0a6e2a284977191bc5b47e46894174) by Zoltan K).
- extract security tasks from local.yml into local-security.yml ([a02926c](https://github.com/kecsi-san/homelab/commit/a02926cad3eee44b38fa2934c61360a364cea7af) by Zoltan K).
- split setup_apt_repos across local-*.yml playbooks by category ([610337e](https://github.com/kecsi-san/homelab/commit/610337e9f83886a40dbced056ca0bfa4398a97e7) by Zoltan K).
- split local.yml into core, dev, and cloud playbooks ([8c30abe](https://github.com/kecsi-san/homelab/commit/8c30abebac35b40f50e060d01be1ce651ef51e31) by Zoltan K).
- extract cosmetic roles into personalise.yml playbook ([73d3457](https://github.com/kecsi-san/homelab/commit/73d3457a50a253595b4d7fef15b090feea92a9d0) by Zoltan K).
- rename pre/post-k8s playbooks to pre/post-kubespray ([f962829](https://github.com/kecsi-san/homelab/commit/f9628290d6fe47e17c9ee4db654e95982fbf37bf) by Zoltan K).
- move AWS Python packages into setup_cloud-aws role ([88d093e](https://github.com/kecsi-san/homelab/commit/88d093ecc9023352f872861b2f54cb77b36f9560) by Zoltan K).
- rename site.yml to k8s-nodes.yml ([980f372](https://github.com/kecsi-san/homelab/commit/980f372208be73eee29d0df927036820c7000716) by Zoltan K).
- move role vars from play level to task level in local.yml ([2302ad3](https://github.com/kecsi-san/homelab/commit/2302ad381e9f66a30b535f3e99bf91f83faa9bb5) by Zoltan K).
- split IaC tooling into terraform and iac-extra roles ([c5ea7e8](https://github.com/kecsi-san/homelab/commit/c5ea7e8d38146b76fc1f551b14e60b7499e33fdd) by Zoltan K).
- move pre-commit from setup_iac-terraform to setup_minimal brew packages ([f36b6ed](https://github.com/kecsi-san/homelab/commit/f36b6ed2ee336ab6a0cf6be98668ede6b88ed591) by Zoltan K).
- move upgrade_brew to upgrade.yml only ([125ce52](https://github.com/kecsi-san/homelab/commit/125ce52061a53821469970b67f27c2f01ba3c885) by Zoltan K).
- set become: false at play level, explicit become: true per role ([57dc933](https://github.com/kecsi-san/homelab/commit/57dc9339f7c690f7d0c8d91eda22a908e5666c39) by Zoltan K).

### Performance Improvements

- install all brew packages in one task instead of looping ([fbaba2b](https://github.com/kecsi-san/homelab/commit/fbaba2b750f82d8e2272e34710ded37da42e6d15) by Zoltan K).

