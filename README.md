# slices-bi

[![skills.sh](https://img.shields.io/badge/skills.sh-slices--bi-black)](https://skills.sh/c2p-cmd/slices-bi-skill)

A skill and Claude Code plugin that teaches Claude to use `slices bi`, the command line tool for
the Basic Infrastructure of [SLICES](https://www.slices-ri.eu/). With it, Claude can create, reach,
extend and release VMs and bare metal machines, including GPU servers, and set them up with
cloud-init.

This is an unofficial community project, not affiliated with or endorsed by SLICES-RI.

## Requirements

- A SLICES account that belongs to a project
- The SLICES CLI with the `bi` extension: see
  [install.md](skills/slices-bi/references/install.md)
- A login: run `slices auth login` yourself before you start

## Install

As a plugin, inside Claude Code:

```
/plugin marketplace add c2p-cmd/slices-bi-skill
/plugin install slices-bi@slices-bi-skill
```

As a plain skill, with [skills.sh](https://skills.sh/c2p-cmd/slices-bi-skill) (add `-g` to install it for all projects):

```bash
npx skills add c2p-cmd/slices-bi-skill
```

Or copy it by hand:

```bash
git clone https://github.com/c2p-cmd/slices-bi-skill
mkdir -p ~/.claude/skills
cp -r slices-bi-skill/skills/slices-bi ~/.claude/skills/
```

Choose either the plugin or the plain skill, not both, or Claude will see the skill twice.

## Use

Ask in your own words, for example:

- "Create two small Ubuntu VMs in Ghent for three hours."
- "Which GPU machines are free on SLICES right now?"
- "Set up a bare metal GPU machine with Docker and the NVIDIA driver."
- "Why did cloud-init not install my packages?"

Machines are shared and time-limited. `slices bi destroy` deletes a machine and its data without
asking, so read such commands before you approve them.

## Status

Checked with slices-cli 2026.1.4 and slices-cli-bi 2.2.1 on 1 January 2027. Flavors, images and
options can change. The included GPU setup file is shortened from one that worked on Ubuntu 24.04.3
with an RTX PRO 4500; the shortened version itself has not been run on a machine.

## License

[MIT](LICENSE)
