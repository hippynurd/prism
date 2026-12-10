# PRISM Roadmap

Snapshot date: 2026-12-10.

PRISM went quiet after May 2026. Life got in the way. This document picks the
thread back up: where PRISM stands, where it is going, and the order the work
should happen in.

The short version: **finish the personal privacy server first, then build a
personal kiosk that pairs with it, then grow toward a group version.** Do the
easiest useful thing next, every time.

## Where PRISM Stands

What exists and works today (see [PRISM_CURRENT_STATE.md](PRISM_CURRENT_STATE.md)
for the detailed snapshot):

- `make build` produces the PRISM Net image on Debian 12.
- PRISM Offline v0.1 is built, checksummed, and boot-tested in a VM and on real
  hardware.
- First boot installs Ollama with a small model and serves the setup page,
  where Iris reads the hardware and recommends services. Larger models unlock
  at 16 GB and 32 GB RAM.
- Iris has read-only "hands" on the dev box: PRISM status, install readiness,
  install blocker diagnosis, AI runner readiness, and capability planning.
- Anything that could change the machine stays blocked from the network on
  purpose (`/hardware`, `/setup/hardware`, `/setup/jobs`).
- CI runs repo validation, shellcheck, and a Python syntax check.

What is not done:

- Native installers exist for Vaultwarden, AdGuard Home, SearXNG,
  Paperless-ngx, Headscale, and Ollama (`net/installers/`), but they still need
  hardening.
- Nextcloud has no installer yet, even though it is listed as a core service.
- The image-clean lifecycle is designed
  ([PRISM_IMAGE_CLEAN_STATE_PLAN_20260516.md](PRISM_IMAGE_CLEAN_STATE_PLAN_20260516.md))
  but not built.
- There are no published, versioned downloads yet.
- Tiny Iris is frozen. Regular Iris runs on stock models.

## Direction Change: Assemble, Don't Invent

The biggest lesson from the pause: PRISM does not need to invent everything.

Debian already has projects that get most of the way to a private home server,
and other projects that fill the gaps. PRISM's value is the opinionated
assembly, the honest hardware guidance, and Iris explaining the machine. It is
not a hand-rolled installer for every service.

So the plan is to evaluate existing Debian-based building blocks and lean on
them wherever they fit. Candidates to evaluate (none of these is decided):

- **FreedomBox**: a Debian pure blend for personal servers, with apps
  installed and managed from a web interface. Already shipped as Debian
  packages.
- **YunoHost**: a Debian-based self-hosting distribution with an app catalog,
  single sign-on, and user management.
- Plain Debian packages and upstream release artifacts, where neither of the
  above covers a service well.

What the evaluation should answer:

- Which PRISM core services each one already installs and updates safely.
- Whether PRISM can sit on top of it (Iris, the setup flow, the MOTD, the
  hardware planner) without fighting it.
- Whether it keeps PRISM's rules: full root access, no telemetry, no cloud
  account, nothing hidden.
- What is left over for PRISM to build itself.

Base OS: stay on Debian. The repo, the build scripts, and the installers are
all Debian, and a headless server does not gain anything from a desktop
distribution such as Linux Mint. Revisit only if the kiosk needs it.

## The Versions, In Order

### 1. PRISM Home: the personal privacy server

The primary product. One box, one owner, core private services, Iris as the
guide. Everything in the README already describes this version.

Target hardware is the hardware PRISM was born on: retired small-form-factor
OptiPlex machines (the 7020 SFF class) with 16 to 32 GB RAM, many of which
cannot run Windows 11 and are headed for recycling. An old gaming PC is an
optional companion for heavier local inference, text-to-speech, or a daily
generated message or image.

The distribution idea: anyone with a pile of similar old machines can download
PRISM, flash it, and get people onto private hosting cheaply.

### 2. PRISM Kiosk: the personal companion

A locked-down, browser-only machine pointed at your own PRISM server. It holds
no data of its own. Turn it on, it opens your PRISM services, and nothing else.
Good for a kitchen, a family room, or a relative who just needs the browser.

The existing
[Kiosk Deconstructor plan](PRISM_KIOSK_DECONSTRUCTOR_PLAN_20260516.md) feeds
this: learn from existing kiosk images, then build the PRISM kiosk from stock
Debian plus a documented profile instead of a hand-edited image.

### 3. PRISM Group: a server for a household, club, or organization

A kiosk without cloud services needs a server behind it that understands more
than one person. That is the group version:

- shared login for everyone in the group
- files that follow the user to whichever kiosk they sit down at
- shared web apps

The use case: groups and organizations that want all of their data to stay on
site, with no cloud dependency. A PRISM Home server plus a PRISM Kiosk is the
working model that shows what this looks like at small scale.

**Proposal, not yet decided:** treat Home and Group as one PRISM project with
two shapes, instead of two separate products. Same base, same Iris, same
installers. Group adds multi-user identity (for example Authelia or the SSO
that comes with the chosen base) and per-user storage. The kiosk works with
either.

## Path To "Download It And Run It On Your Own Hardware"

These are the steps between today and a PRISM Home download that a stranger
can trust. They are roughly in order, easiest first.

1. **Pick the base.** Finish the FreedomBox / YunoHost / plain Debian
   evaluation above, and decide which installers PRISM keeps and which it
   hands off.
2. **Fix the Vaultwarden installer.** `net/installers/install-vaultwarden.sh`
   and `net/setup-jobs/install_vaultwarden.sh` download
   `vaultwarden-x86_64-unknown-linux-musl.tar.gz` from the upstream
   `releases/latest` URL. Upstream Vaultwarden ships container images rather
   than standalone release binaries, so that URL probably does not exist.
   Confirm, then switch to a source that does (a distro package, the chosen
   base's app, or extracting the binary from the official image).
3. **Harden the remaining installers.** Make each one safe to re-run, pin or
   verify what it downloads, and report honestly when it fails. Add Nextcloud,
   or take it from the chosen base.
4. **Build the image-clean step.** Implement the lifecycle in the image-clean
   plan: strip dev SSH keys, remove dev-only hosts and fixed addresses, and
   require the owner to choose their own password on first boot.
5. **Publish versioned images.** Have CI build the image, publish it as a
   versioned release, and attach checksums. Document how to verify a download
   before flashing it.
6. **Write the flash-and-boot guide.** One page, from download to meeting Iris.
7. **Start PRISM Kiosk.** Build the read-only kiosk metadata analyzer from the
   Kiosk Deconstructor plan, then a first kiosk profile that points at a PRISM
   Home server.
8. **Prototype PRISM Group.** Multi-user login and per-user files on the same
   base, tested with a kiosk.

## Nice Overlaps

- A deploy or PXE workflow can stamp the PRISM image onto a stack of identical
  OptiPlex machines, and Iris finishes each one on first boot. Cheap
  mass-deployment of private servers is exactly the distribution idea above.
- Kiosk lockdown work and the Kiosk Deconstructor are the same problem seen
  from two sides. What is learned on one feeds the other.

## Open Questions

- Which existing Debian project does PRISM build on, if any?
- Does Iris stay a PRISM-only layer, or does she also manage the chosen base's
  apps?
- Home and Group as one project with two shapes, or two products?
- What does the kiosk run: stock Debian with a kiosk browser, or something
  smaller?
