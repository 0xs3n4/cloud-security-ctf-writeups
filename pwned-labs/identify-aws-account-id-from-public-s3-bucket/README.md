# Pwned Labs — Identify the AWS Account ID from a Public S3 Bucket

> **Platform:** [Pwned Labs](https://pwnedlabs.io/) · **Lab:** [Identify the AWS Account ID from a Public S3 Bucket](https://app.pwnedlabs.io/labs/identify-the-aws-account-id-from-a-public-s3-bucket)
> **Category:** Cloud / AWS / S3 / Recon · **Difficulty:** Easy · **Status:** ✅ Solved
> **Tools:** `nmap`, `curl`, `aws-cli`, [`s3mbura`](https://github.com/0xs3n4/s3mbura) · **Rabbit hole:** `dsnap`, `aws ec2 copy-snapshot`

> **Spoiler / responsible-disclosure policy:** the recovered account ID (which *is* the flag here) and any
> credentials are **redacted**. The goal is to document the *method* and — honestly — the two detours that
> cost me hours, not to hand out the answer. All activity was performed inside the authorised Pwned Labs
> environment.

---

## TL;DR

The flag is the **12-digit AWS account ID** that owns a public S3 bucket. The intended path is tiny:

1. **Scan** the target IP → one open port, `80/tcp`.
2. **View the web page** → its images load from `https://mega-big-tech.s3.amazonaws.com/...` → the public
   bucket name is `mega-big-tech`.
3. **Recover the owner account ID** from that bucket using the **`s3:ResourceAccount` condition-key** trick
   (Ben Bridts / Plerion), automated by `s3mbura --account-id`. 🏁

What actually happened is that I spent most of the lab *not* on that path: an `nmap` that swore the host was
down (missing `-Pn`), and a deep **EC2-snapshot rabbit hole** that the lab dangles in front of you. This
write-up keeps both detours in, because the lesson isn't the technique — it's **not tunnel-visioning on the
first thing you know**.

---

## 1. The setup — and my wrong turn

The lab gives you a target IP and a set of AWS credentials. My first move was to see what the IP *was*:

```console
$ nslookup 54.204.171.32
54.204.171.32.in-addr.arpa  name = ec2-54-204-171-32.compute-1.amazonaws.com.
```

An EC2 instance. With credentials in hand, my instinct screamed "enumerate EC2, find a snapshot, dump it."
So I did — and the lab *rewards* that instinct just enough to keep you digging:

```console
$ aws ec2 describe-snapshots --owner-ids <redacted>
# ... several snapshots come back ...

$ dsnap get snap-05d6918c4a67d837f
Selected snapshot with id snap-05d6918c4a67d837f
ValidationException: An error occurred (ValidationException) when calling the
ListSnapshotBlocks operation: Public snapshots are not supported
```

So I pivoted to the HackTricks playbook: copy the snapshot into my own account, build a volume, mount it.

```console
$ aws ec2 copy-snapshot --source-region us-east-1 --source-snapshot-id snap-02eb8145e3a7b9840 --region us-east-1
$ aws ec2 create-volume --snapshot-id snap-0bee03d92f31d5754 --availability-zone us-east-1a --volume-type gp3
An error occurred (IncorrectState) when calling the CreateVolume operation:
Snapshot is in invalid state - error
```

Some snapshots were simply un-dumpable. But I wasn't about to quit — I kept copying until **one finally built
a clean volume**, and then I went the whole way: spun up an instance, attached the dumped volume, mounted it,
and started grepping the filesystem for anything that looked like a secret.

```console
# the one that actually worked: copy -> build volume -> attach to a running instance
$ aws ec2 create-volume --snapshot-id snap-063e77bc260a7f1ae --availability-zone us-east-1a --volume-type gp3
$ aws ec2 attach-volume --volume-id vol-0cb4e95f4b19e7210 --instance-id i-03cc0e464801a9930 --device /dev/sdd
# then: ssh in, mount /dev/xvdd, and spend hours...
#   grep -ri 'password\|secret\|aws_access_key\|AKIA\|flag' /mnt/dump
#   find /mnt/dump -name '*.env' -o -name 'credentials' -o -name '*.pem' ...
```

I spent **hours** combing that mounted volume for a hidden credential or flag. There was nothing — the
filesystem held no secret the lab wanted. **The EC2 snapshots are a decoy** from start to finish; the
intended solution never touches EC2 at all.

> 🕳️ **Rabbit hole (the honest part):** given "an EC2 + credentials", dumping a snapshot is a perfectly
> reasonable idea — it's a real technique, and I ran it to completion: copied a snapshot, built a volume,
> attached it to an instance, mounted it, and grepped for secrets for hours. All of it wasted, because I
> committed to the technique *before confirming the host even exposed a service worth attacking*. The actual
> door was a web page on port 80 the whole time. Recon first, commit second.

---

## 2. The `-Pn` lesson — why nmap said "host down" but curl worked

Here's the mistake that cost the most time. I scanned the target and nmap told me there was nothing there:

```console
$ nmap -sV -T4 -p- 54.204.171.32
Starting Nmap 7.95 ( https://nmap.org )
Note: Host seems down. If it is really up, but blocking our ping probes, try -Pn
Nmap done: 1 IP address (0 hosts up) scanned in 2.20 seconds
```

`0 hosts up`. I took that at face value and assumed the box had no network surface — which is exactly what
pushed me back toward the EC2/snapshot angle.

**What's really going on:** by default nmap does *host discovery* first — it pings the target (ICMP echo +
a couple of TCP probes) and, if nothing answers, it declares the host **down** and **never scans the ports
at all**. AWS security groups almost always **drop ICMP**, so the host looks dead to nmap even though a web
server is happily listening on `:80`.

The fix is `-Pn` — **skip host discovery, treat the host as up, scan anyway**:

```console
$ nmap -Pn 54.204.171.32
Starting Nmap 7.95 ( https://nmap.org )
Nmap scan report for ec2-54-204-171-32.compute-1.amazonaws.com (54.204.171.32)
Host is up (0.099s latency).
Not shown: 999 filtered tcp ports (no-response)
PORT   STATE SERVICE
80/tcp open  http
```

There it is — `80/tcp open http`. The whole lab opens up from this one flag.

> **Lesson:** against any cloud host (AWS/Azure/GCP), **always scan with `-Pn`.** ICMP is filtered by
> default, so nmap's "host seems down" means "I couldn't ping it", **not** "there are no open ports". The
> giveaway was in the output the whole time: *"blocking our ping probes, try -Pn."*

This also explains a detail that confused me earlier: `curl` to the same IP worked fine while nmap "failed."
That's not a contradiction — **`curl` never pings.** It opens a TCP connection straight to port 80, so it
was reaching the exact service nmap refused to look for. When a raw `curl` succeeds but nmap says the host is
down, that's your `-Pn` tell.

---

## 3. Recon — from the web page to the bucket

With port 80 confirmed, fetch the page and read the **HTML source**:

```console
$ curl -s http://54.204.171.32/ | grep -o 'https://[^"]*s3[^"]*'
https://mega-big-tech.s3.amazonaws.com/images/workpro1.jpg
https://mega-big-tech.s3.amazonaws.com/images/phonepro1.jpg
https://mega-big-tech.s3.amazonaws.com/images/watchpro1.jpg
...
```

The "Mega Big Tech" storefront serves every product image out of S3. The host part of those URLs *is* the
bucket name: **`mega-big-tech`**. That single string is the whole foothold — everything from here targets
that bucket.

---

## 4. Anonymous enumeration of the bucket

Point [s3mbura](https://github.com/0xs3n4/s3mbura) at the bucket name — no credentials needed yet:

```console
$ s3mbura mega-big-tech
[LOW ] mega-big-tech  Bucket exists in us-east-1; HeadBucket succeeded (anonymous)
[HIGH] mega-big-tech  Bucket is anonymously listable
[HIGH] mega-big-tech  Objects are listable; 19 key(s)

=== mega-big-tech ===
  Status         exists, HeadBucket allowed (HTTP 200)
  Region         us-east-1 (x-amz-bucket-region header)
  Anonymous can  list
  Listing        18 file(s) in 1 folder(s)

  Objects:
    images/
      banner.jpg
      notepro1.jpg … workpro4.jpg
```

The bucket is **anonymously listable** and holds 19 readable objects under `images/`. No secrets in the
objects themselves (they're just product photos) — but for this lab we don't need the *contents*. We need
the **owner's account ID**, and any one readable key is enough to probe for it.

---

## 5. The technique — recovering an account ID via `s3:ResourceAccount`

This is the actual point of the lab. AWS exposes a global condition key, **`s3:ResourceAccount`**, that
evaluates to the account ID that *owns the bucket you're requesting*. You can turn that into an oracle:

1. In **your own** AWS account, create a role whose policy **allows `s3:GetObject`** on the target object,
   but **gated on a condition** like `StringLike: s3:ResourceAccount = "1*"`.
2. Assume the role and try to read a known-readable object (e.g. `images/banner.jpg`).
   - **Allowed (HTTP 200)** → the owner account ID matches the pattern.
   - **Denied (HTTP 403)** → it doesn't.
3. Walk the 12 digits one position at a time (`0*`, `1*`, … then `10*`, `11*`, …). Each confirmed digit
   narrows the search. Worst case ≈ **120 requests** to pin down all 12 digits.

Nothing here is a vuln in the bucket per se — it's a well-known **recon primitive**: a public, readable
object is enough to leak which account owns it. `s3mbura` automates the whole digit-walk behind
`--account-id`.

---

## 6. Running it with s3mbura — and the profile/role gotcha

The `--account-id` probe needs three things lined up, and I got the alignment wrong twice before it worked:

- `--signed` with a `--profile` whose credentials are in **an account you control**;
- `--account-id-role` = a role **in that same account** that the profile can `sts:AssumeRole`;
- a **readable object key** on the target (`--account-id-key`), since the role assembles the conditioned
  `GetObject` against it.

My first attempts failed on **cross-account AssumeRole** — I pointed a profile in one account at a probe role
in a *different* account:

```console
$ s3mbura mega-big-tech --signed --profile <profile-A> \
    --account-id --account-id-role arn:aws:iam::<ACCT-B>:role/<probe> --account-id-key images/banner.jpg -v

WARNING s3mbura: assume_role failed during account-id enum: An error occurred (AccessDenied)
  when calling the AssumeRole operation: User: arn:aws:iam::<ACCT-A>:user/<user> is not
  authorized to perform: sts:AssumeRole on resource: arn:aws:iam::<ACCT-B>:role/<probe>
```

> 🐛 **Gotcha:** the probe role has **nothing to do with the target's account** — it's just a role of
> *yours* used to sign the conditioned requests. It **must live in the same account as `--profile`**, and
> that principal must be allowed to assume it. Mismatch the accounts and you get `AccessDenied` on
> `sts:AssumeRole` every time, no matter how the bucket is configured.

Once the profile and the probe role were in the **same** account (and `images/banner.jpg` passed as a known
readable key), the digit-walk ran and resolved the owner:

```console
$ s3mbura mega-big-tech --signed --profile <your-account-profile> \
    --account-id \
    --account-id-role arn:aws:iam::<YOUR_ACCOUNT_ID>:role/<probe-role> \
    --account-id-key images/banner.jpg -v

[MED ] mega-big-tech  Owner AWS account ID recovered: 1075********
        probe_key: images/banner.jpg
        method: s3:ResourceAccount

=== mega-big-tech ===
  Region         us-east-1
  Owner account  1075********          # 🏁 the flag (redacted)
  Anonymous can  list
```

---

## 7. The flag

The **owner AWS account ID** of `mega-big-tech` (`1075********`, redacted) **is** the flag. Submit it and the
lab is solved.

The irony of the whole run: the solution was a single readable product image and ~120 tiny signed requests.
Everything else — the EC2 instance, the snapshots, `dsnap`, `copy-snapshot` — was scenery I walked into
because I started attacking before I finished looking.

---

## 8. Defensive takeaways

- **An account ID leaks from any public object.** You cannot fully *hide* `s3:ResourceAccount`, but you can
  deny attackers the readable object that makes the probe trivial. **Enable Block Public Access** and don't
  serve assets straight from a world-readable bucket; put a CDN / private origin in front.
- **Account IDs are recon, not harmless.** They feed role-ARN guessing, cross-account trust abuse, and
  targeted phishing. Treat a leaked account ID as the first rung of a ladder, not a trivia fact.
- **Scope condition keys correctly.** `s3:ResourceAccount` is great *in your own* policies to pin access to
  known accounts — but it doesn't protect *you* from being fingerprinted by others.
- **For the defender reading nmap results:** ICMP filtering (the AWS default) is not "stealth." A `-Pn` scan
  walks right past it. Don't assume a host is unreachable just because it won't answer a ping.

---

## Appendix — command recap

```bash
# 0. the detour to avoid: EC2/snapshot dumping is a decoy here — skip it

# 1. scan WITH -Pn (AWS drops ICMP; a plain nmap wrongly reports "host down")
nmap -Pn 54.204.171.32                 # -> 80/tcp open http

# 2. read the page source; the image host IS the bucket name
curl -s http://54.204.171.32/ | grep -o 'https://[^"]*s3[^"]*'
#    -> mega-big-tech.s3.amazonaws.com  => bucket: mega-big-tech

# 3. anonymous enumeration (confirms a readable object key)
s3mbura mega-big-tech

# 4. recover the owner account ID (the flag) via s3:ResourceAccount.
#    NOTE: the probe role must be in the SAME account as --profile, and be assumable by it.
s3mbura mega-big-tech --signed --profile <your-account-profile> \
  --account-id \
  --account-id-role arn:aws:iam::<YOUR_ACCOUNT_ID>:role/<probe-role> \
  --account-id-key images/banner.jpg -v
```

---

*Written as part of my cloud-security CTF journey. Tool used/built: [s3mbura](https://github.com/0xs3n4/s3mbura).*
