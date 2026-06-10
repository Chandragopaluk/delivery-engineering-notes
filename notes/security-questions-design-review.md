# Security questions a delivery manager should ask in design review

Security review has specialists. This note is about the layer before them: the questions a delivery manager can ask in an ordinary design review that catch problems while they're still cheap. None require technical depth; all require the willingness to ask.

## Identity and access

- **"Who can access this, and how do we take access away?"** The second half is the real question. Granting access is always designed; revocation (leavers, role changes, vendor offboarding) is the part that gets forgotten and the part auditors find.
- **"Are there any shared accounts or credentials in this design?"** Shared service accounts with passwords in a team wiki are a recurring finding in every sector. If the answer involves a spreadsheet of passwords, stop the review.
- **"What can the most privileged account do, and who watches it?"** Admin accounts that can act invisibly are how both breaches and internal fraud happen.

## Data

- **"What's the most sensitive data this touches, and does it need to?"** Half of data risk is data the system collects out of habit rather than need. Removing it is cheaper than protecting it.
- **"Where does data go when it leaves this system?"** Integrations, exports, reports, backups. The diagram usually shows the system; the risk usually lives in the arrows.
- **"What happens to data when this is decommissioned?"** Asked at design time, it's a line in a document. Asked at decommission time, it's a programme.

## Secrets and configuration

- **"Where do credentials and API keys live?"** The answer should name a secrets manager or vault. Answers involving config files, environment files committed to source control, or "the deployment script" are findings.
- **"If a key leaked today, how would we know, and how fast could we rotate it?"** Detection and rotation speed matter more than the hope of never leaking.

## Failure and abuse

- **"What's the worst thing a malicious user could do with the access this design gives them?"** Designs are reviewed for what users should do; abuse cases ask what they could do. Five minutes of this conversation is the cheapest security testing available.
- **"How would we know we'd been breached?"** If the design has no logging or alerting story, the honest answer is "we'd find out from someone else", which is worth hearing said aloud.
- **"What's the recovery plan if this system's data is encrypted or destroyed?"** Backup existence is always claimed; backup restoration is rarely tested. Ask when the restore was last exercised, same discipline as asking when failover was last run.

## Supply chain

- **"What third-party components does this depend on, and who tracks their vulnerabilities?"** Most code in any modern system is someone else's. Dependency alerting (e.g. Dependabot or equivalent) should be on by default; "we'd hear about big ones in the news" is the answer to push back on.
- **"What access are we giving this vendor, and is it more than they need?"** Vendor tools commonly request broad access because asking once is easier than asking twice. Broad grants outlive the project that made them.

## The meta-point

None of these questions require knowing how the answer should be implemented. They require knowing that an answer should exist. A design team with good answers will have them in seconds; a design team without them has just been handed the gift of finding out in a review instead of an incident. That asymmetry is the delivery manager's entire security job.
