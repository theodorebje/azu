# Security Policy

## TL;DR

<!-- TODO: the tldr is way too long nobody is going to read this wtf -->

Azu is reasonably secure for **my own** threat model. It is not a general-purpose security boundary, and you should not treat it as one until at least the 1.0 release, or even ever.

Azu's security is bounded by SSH Agent's. If you do not view your SSH Agent as secure enough, then Azu will certainly not be either. Azu does not, and never will, attempt to be more secure than SSH Agent. Azu's security model revolves solely on reducing the additional security implications from using Azu on top of SSH Agent.

Vulnerabilities may or may not be handled in public and may or may not take a while to get resolved.

I definitely wouldn't install this on every device in an enterprise fleet, but I would personally install it on my own machine because it is a lot more convenient than `sudo` and frankly "good enough" for my personal workstation.

Use at your own risk.

## Supported Versions

Only the latest tagged release or commit at `origin/main` are officially supported.

Azu is currently pre-1.0 alpha software; expect bugs and the odd vulnerability.

## Reporting a Vulnerability

If you wish to report vulnerabilities, please send me an email at <fosseder@danwin1210.de>. Here's my public key in case you wish to encrypt the email (optional but preferable):

```pgp
-----BEGIN PGP PUBLIC KEY BLOCK-----
mDMEajW9xhYJKwYBBAHaRw8BAQdAz7Z7ONsrjB7hUtWVVhZu0lWhVZww0p1rryjF
RpNfI1i0VVRoZW9kb3JlIEJqZXJuaGVkIChHaXRIdWI6IEB0aGVvZG9yZWJqZSAv
IEdpdExhYjogQGZvc3NlZGVyKSA8Zm9zc2VkZXJAZGFud2luMTIxMC5kZT6IlgQT
FgoAPhYhBFwlePsKfhn1NPyL2lziYjm210ELBQJqNb3GAhsDBQkB4TOABQsJCAcC
BhUKCQgLAgQWAgMBAh4BAheAAAoJEFziYjm210ELxpEA/1yDrQ/cbUR90dnwno3A
q6HanGp826u5Ivy1jfffNcNiAP0bCzjWw9O1IwLNbcyn3oQszoH2b78vSV55qBQU
f4pXCLg4BGo1vcYSCisGAQQBl1UBBQEBB0DBM9wl2XMsct7nMH5/HiBh6stA1K0q
hSUSv2fBKrrcbAMBCAeIfgQYFgoAJhYhBFwlePsKfhn1NPyL2lziYjm210ELBQJq
Nb3GAhsMBQkB4TOAAAoJEFziYjm210ELOuABAJYY9oawCD1LW1iiQWymSmIRCeXM
Y19NpnED2VREzFifAQCQHo5L5Aj1bACYp092H7HWEl4Ao/I8cRVkiJGUD9O6Cw==
=a9EI
-----END PGP PUBLIC KEY BLOCK-----
```

Due to the rapid development of Azu, you may instead publically report vulnerabilities in the GitHub Issues section if you view this as preferable for whatever reason.

## Security Fixes

Security fixes happen on a best-effort basis. I've never dealt with security-critical before and I am a relatively new open-source maintainer. Updates and responses to security vulnerabilities may therefore be delayed by up to a week depending on how busy I am with other things in life. 

## No Bug Bounty

I am a student this is just a hobby project for me, so no monetary compensation is offered.

If you wish, I can give you a mention both in the [`README.md`](./README.md) and this [`SECURITY.md`](./SECURITY.md) policy, but I am afraid that I can't do much more than that.

## Is Azu really secure?

This will of course depend on your threat model. For me, it is reasonably secure. Assuming Azu contains no vulnerabilities, it is only possible to authenticate using Azu from the same context that it is possible to grab your private keys from SSH Agent in.

For me personally, my unlocked private keys are probably the most valuable target on my machine. Azu guarantees that Azu will only be usable if your SSH keys are unlocked. If you've secured your SSH Agent well enough, then you will most likely find Azu to be adequately secure as well.

Azu's configuration file is intentionally restrictive. It does not permit you to make Azu less secure than it was intended to be – you can only configure it to be even more secure.

### Trusting your own software

Along with SSH Agent, Azu assumes that the rest of your system is free from RCE vulnerabilities. Assuming a program such as curl has an RCE, Azu could be trivially abused as a privilege escalation tool.

If you want a tiny bit of extra security (by obscurity), avoid installing the `azu-sudo-shim` so that running `sudo` won't just automatically give the attacker root access. This won't stop a dedicated-enough attacker, though.

## Password Managers

It is recommended to use Azu in combination with a password manager with SSH Agent integration, such as KeepassXC. This allows for automatic locking and unlocking of your SSH Agent together with the rest of your passwords.

Remember to lock your password manager whenever you walk away from your computer.

## Can I trust *you*?

This should be the most important question for any software as privileged as this. 

The short answer is extremely simple:

***NO!***

The long answer is that, as with any software, I highly recommend you to read the source code before installing Azu precisely because you can't trust me. The only thing you can trust is that the code does exactly what it is programmed to do ([and you might not even be able to trust that](https://www.cs.cmu.edu/~rdriley/487/papers/Thompson_1984_ReflectionsonTrustingTrust.pdf))!

Read the code and decide for yourself if Azu is trustworthy enough.

If you were put off by anything in this document or Azu itself, *especially* the kawaii azunyan crate, you are not the target audience for Azu!!

nyaaaa 

## Can I trust Azu's dependencies?

<!-- TODO: Remove the joke before 1.0 笑 -->

Idk, can you??

Regardless, Azu aims to be free of dependencies before its 1.0 release to reduce the codebase size.
