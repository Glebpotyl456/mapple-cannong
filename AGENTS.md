## iOSOnAnd tracker

Target Xiaomi Redmi Note 9T M2007J22G (cannong). Upstream repo Egzotyczny12/mapple-cannong, fork Glebpotyl456/mapple-cannong, page https://hackios.appaiproxy.com/device/redmi-note-9t. Keep cli.mjs outside the repo (~/.local/share/iosonand/cli.mjs), read it in full and verify its SHA-256 against the live https://hackios.appaiproxy.com/cli.mjs and REFS.md before running (the pinned REFS.md hash may be stale). Follow the installed tracker skill (latest at https://hackios.appaiproxy.com/SKILL.md) at .claude/skills/iosonand-tracker/SKILL.md. Read ~/.config/iosonand/agent-prefs.json and ask once about missing preferences for tracker updates and release posts (auto, ask, off). Respect each preference after boots and releases. Always show the file and caption and obtain approval before uploading any photo or video. Support claims with public logs, captures or pushed documentation. Leave unproven results unknown. Never publish personal information, credentials, firmware or vendor files. Always ask before wiping, flashing, or booting an image on the phone.

## Implementation

Prefer existing crates.io libraries for standard formats and protocols. Reuse reviewed, revision-pinned upstream Rust libraries through Cargo for project-specific features. Never wrap or shell out to op10tool or oneios-tool. Keep new host commands in cannongctl. Check licenses, preserve notices and credit dependencies. Write new logic in Rust except where XNU, IOKit, existing patches or vendor ABIs require C or C++. Keep Python confined to local development scripts.

