---
title: "Plugins"
description: "Plugins is a collection of plugins for Haraka that extend its functionality."
canonical_url: "https://haraka.github.io/plugins"
---
# Plugins

> Plugins is a collection of plugins for Haraka that extend its functionality.

To create your own plugin, see [Write a Plugin](https://github.com/haraka/Haraka/wiki/Write-a-Plugin).

## Installing NPM packaged plugins

Plugins can be installed in the directory where Haraka was installed (where depends on your OS platform and whether you specified `-g`) or the Haraka install directory (haraka -i this_path). This example installs *my-great-plugin* in the Haraka install directory:

```text
cd /etc/haraka
npm install haraka-plugin-my-great-plugin
```

NPM then installs the plugin and its dependencies in a `node_modules` directory within the Haraka install directory.

## Plugin Registry

A comprehensive list of known plugins. Create a PR to add yours to these lists.

### Auth Plugins

| Name | Description |
| --- | --- |
| [auth-enc-file](https://github.com/AuspeXeu/haraka-plugin-auth-enc-file) | Auth against user/pass in an encrypted file |
| [flat_file](https://github.com/haraka/Haraka/blob/master/docs/plugins/auth/flat_file.md) | Auth against user/pass in a file |
| [auth_bridge](https://github.com/haraka/Haraka/blob/master/docs/plugins/auth/auth_bridge.md) | Auth against remote MTA |
| [auth-imap](https://github.com/haraka/haraka-plugin-auth-imap) | Auth against IMAP server |
| [auth_ldap](https://github.com/haraka/haraka-plugin-auth-ldap) | Auth against LDAP |
| [auth_proxy](https://github.com/haraka/Haraka/blob/master/docs/plugins/auth/auth_proxy.md) | Auth against remote MTA |
| [auth_vpopmaild](https://github.com/haraka/Haraka/blob/master/docs/plugins/auth/auth_vpopmaild.md) | Auth against vpopmaild |
| [dkim](https://github.com/haraka/haraka-plugin-dkim) | DKIM sign & verify |
| [dovecot](https://github.com/haraka/haraka-plugin-dovecot) | SMTP AUTH & recipient validation against dovecot |
| [LDAP](https://github.com/haraka/haraka-plugin-ldap) | Aliases, Auth, and Recipient validation from LDAP |
| [mailauth](https://www.npmjs.com/package/haraka-plugin-mailauth) | Email Auth (SPF, DKIM, DMARC, ARC, & BIMI) |
| [opendkim](https://www.npmjs.com/package/haraka-plugin-opendkim) | DKIM sign and verify email messages |
| [spf](https://github.com/haraka/haraka-plugin-spf) | Perform SPF checks |

### Queue Plugins

| Name | Description |
| --- | --- |
| [discard](https://github.com/haraka/Haraka/blob/master/docs/plugins/queue/discard.md) | queues messages to /dev/null |
| [kafka](https://github.com/benjamonnguyen/haraka-plugin-queue-kafka) | Queue inbound mail to a Kafka topic |
| [lmtp](https://github.com/haraka/Haraka/blob/master/docs/plugins/queue/lmtp.md) | deliver queued messages via LMTP |
| [mongodb](https://github.com/Helpmonks/haraka-plugin-mongodb) | Queue emails to MongoDB |
| [qmail-queue](https://github.com/haraka/Haraka/blob/master/docs/plugins/queue/qmail-queue.md) | queue to qmail |
| [quarantine](https://github.com/haraka/Haraka/blob/master/docs/plugins/queue/quarantine.md) | queue to a quarantine directory |
| [rabbitmq](https://github.com/haraka/haraka-plugin-queue-rabbitmq) | queue to RabbitMQ |
| [rails](https://github.com/mailprotector/haraka-plugin-queue-rails) | queue messages to a Rails app using [Action Mailbox](https://guides.rubyonrails.org/action_mailbox_basics.html) |
| [smtp_bridge](https://github.com/haraka/Haraka/blob/master/docs/plugins/queue/smtp_bridge.md) | Bridge SMTP sessions to another MTA |
| [smtp_forward](https://github.com/haraka/Haraka/blob/master/docs/plugins/queue/smtp_forward.md) | Forward emails to another MTA |
| [smtp_proxy](https://github.com/haraka/Haraka/blob/master/docs/plugins/queue/smtp_proxy.md) | Proxy SMTP connections to another MTA |
| [wildduck](https://github.com/nodemailer/haraka-plugin-wildduck) | queue messages to Wild Duck |

### Filtering Plugins

| Name | Description |
| --- | --- |
| [attachment](https://github.com/haraka/haraka-plugin-attachment) | Restrict attachment types |
| [avg](https://github.com/haraka/haraka-plugin-avg) | AVG antivirus scanner |
| [clamd](https://github.com/haraka/haraka-plugin-clamd) | Anti-Virus scanning with ClamAV |
| [data.signatures](https://github.com/haraka/Haraka/blob/master/docs/plugins/data.signatures.md) | Block emails whose bodies match signatures |
| [dcc](https://github.com/haraka/haraka-plugin-dcc) | Distributed Checksum Clearinghouse |
| [esets](https://github.com/haraka/haraka-plugin-esets) | Virus scanning with ESET Mail Security |
| [messagesniffer](https://github.com/haraka/haraka-plugin-messagesniffer) | Anti-spam via [MessageSniffer](http://www.armresearch.com/Products/) |
| [milter](https://github.com/haraka/haraka-plugin-milter) | milter support |
| [rspamd](https://github.com/haraka/haraka-plugin-rspamd) | Scan emails with rspamd |
| [spamassassin](https://github.com/haraka/haraka-plugin-spamassassin) | Scan emails with SpamAssassin |
| [uribl](https://github.com/haraka/haraka-plugin-uribl) | Block based on URI blacklists |

### Every other Plugin

| Name | Description |
| --- | --- |
| [access](https://github.com/haraka/haraka-plugin-access) | ACLs based on IPs, domains, email addrs, etc. |
| [accounting_files](https://github.com/acharkizakaria/haraka-plugin-accounting-files/blob/master/README.md) | Retrieve, Store and Archive custom information of outbound traffic |
| [aliases](https://github.com/haraka/Haraka/blob/master/docs/plugins/aliases.md) | Email aliases |
| [ASN](https://github.com/haraka/haraka-plugin-asn) | Get ASN info for remote senders |
| [block_me](https://github.com/haraka/Haraka/blob/master/docs/plugins/block_me.md) | Populate block list via forwarded emails |
| [bounce](https://www.npmjs.com/package/haraka-plugin-bounce) | Many options for bounce processing |
| [delay_deny](https://github.com/haraka/Haraka/blob/master/docs/plugins/delay_deny.md) | Delays all pre-DATA 'deny' results |
| [dns-list](https://github.com/haraka/haraka-plugin-dns-list) | Check remote MTAs against DNS black, white, and karma lists |
| [dovecot](https://github.com/haraka/haraka-plugin-dovecot) | Recipient validation & SMTP AUTH against dovecot |
| [early_talker](https://github.com/haraka/haraka-plugin-early_talker) | Reject remotes that talk early |
| [fcrdns](https://github.com/haraka/haraka-plugin-fcrdns) | Forward Confirmed reverse DNS |
| [geoip](https://github.com/haraka/haraka-plugin-geoip) | get geographic information about mail senders |
| [greylist](https://github.com/haraka/haraka-plugin-greylist) | Greylisting |
| [headers](https://github.com/haraka/haraka-plugin-headers) | Inspect and verify various email headers |
| [helo.checks](https://github.com/haraka/haraka-plugin-helo.checks) | Validity checks of the HELO string |
| [karma](https://github.com/haraka/haraka-plugin-karma) | Dynamic scoring of incoming connections |
| [known-senders](https://github.com/haraka/haraka-plugin-known-senders) | Reward emails from those you send mail to |
| [LDAP](https://github.com/haraka/haraka-plugin-ldap) | Aliases, Auth, and Recipient validation from LDAP |
| [Limit](https://github.com/haraka/haraka-plugin-limit) | Apply many types of limits to SMTP connections |
| [elasticsearch](https://github.com/haraka/haraka-plugin-elasticsearch/) | Store message metadata in Elasticsearch |
| [log reader](https://github.com/haraka/haraka-plugin-log-reader) | extract log entries from the haraka log file |
| [syslog](https://github.com/haraka/haraka-plugin-syslog) | Log to syslog |
| [mail_from.is_resolvable](https://github.com/haraka/haraka-plugin-mail_from.is_resolvable) | Verifies the MAIL FROM domain resolves to a MX |
| [outbound-logger](https://github.com/mr-karan/haraka-plugin-outbound-logger) | JSON logging of outbound email traffic. Logs useful metadata about delivered/bounced emails |
| [p0f](https://github.com/haraka/haraka-plugin-p0f) | TCP Fingerprinting |
| [prevent_credential_leaks](https://github.com/haraka/Haraka/blob/master/docs/plugins/prevent_credential_leaks.md) | Prevent users from emailing their credentials |
| [process_title](https://github.com/haraka/Haraka/blob/master/docs/plugins/process_title.md) | Populate `ps` output with activity counters |
| [recipient-routes](https://github.com/haraka/haraka-plugin-recipient-routes) | Route emails based on their recipient(s) |
| [redis](https://github.com/haraka/haraka-plugin-redis) | multi-purpose Redis db connection(s) |
| [rcpt_to.in_host_list](https://github.com/haraka/Haraka/blob/master/docs/plugins/rcpt_to.in_host_list.md) | Define local email domains in a file |
| [rcpt_to.ldap](https://github.com/haraka/haraka-plugin-rcpt-ldap) | Validate recipients against LDAP |
| [rcpt-postgresql](https://github.com/haraka/haraka-plugin-rcpt-postgresql) | validate recipients against PostgreSQL |
| [qmail-deliverable](https://github.com/haraka/haraka-plugin-qmail-deliverable) | Validate recipients against Qmail-Deliverable |
| [record_envelope_addresses](https://github.com/haraka/Haraka/blob/master/docs/plugins/record_envelope_addresses.md) | Adds message headers with ENV recips |
| [relay](https://github.com/haraka/haraka-plugin-relay) | Manage relay permissions |
| [reseed_rng](https://github.com/haraka/Haraka/blob/master/docs/plugins/reseed_rng.md) | Reseed the RNG |
| [batv-srs](https://www.npmjs.com/package/haraka-plugin-batv) | BATV & SRS |
| [srs](https://github.com/swerter/haraka-plugins/blob/master/plugins/srs.js) | Sender Rewriting Scheme |
| [tarpit](https://github.com/haraka/Haraka/blob/master/docs/plugins/tarpit.md) | Slow down connections |
| [tls](https://github.com/haraka/Haraka/blob/master/docs/plugins/tls.md) | Implements TLS |
| [toobusy](https://github.com/haraka/Haraka/blob/master/docs/plugins/toobusy.md) | Defers connections when too busy |
| [vmta](https://github.com/haraka/haraka-plugin-vmta/blob/master/README.md) | Virtual MTA management |
| [watch](https://github.com/haraka/haraka-plugin-watch) | Watch live SMTP traffic in a web interface |
| [wildduck](https://github.com/nodemailer/haraka-plugin-wildduck) | provides recipient checks against Wild Duck |
| [xclient](https://github.com/haraka/Haraka/blob/master/docs/plugins/xclient.md) | Implements XCLIENT |
| [save-sent](https://github.com/AprilGrimoire/haraka-plugin-save-sent) | Save sent emails on the serverside to a mailbox of the sender |


## Sitemap

See the full [sitemap](https://haraka.github.io/sitemap.md) for all pages.
