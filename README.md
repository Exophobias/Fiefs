# Fiefs

## Description

Fiefs is a Minecraft plugin that allows faction members to create fiefs (sub-factions) within [Medieval Factions](https://github.com/Dans-Plugins/Medieval-Factions). Fiefs function as sub-factions, allowing for more granular organization within a faction.

## Installation

### Patriam fork and supported target

This fork targets **Paper 26.3 on Java 25**, declared in
[`minecraft-versions.json`](minecraft-versions.json). Build the shipping jar with
`mvn -Ppaper-26.3 clean package`; the default API remains paired with the MockBukkit test runtime.
CI checks the shipping jar's Bukkit references and Java bytecode against the resolved Paper API.
These source/build checks do not replace a live server acceptance check.

The source integrates Dans-Plugins/Fiefs through `3175f326` (`1.3.1-SNAPSHOT` upstream), while
preserving the published `0.12.1-SNAPSHOT-8-8-2026` coordinate and the Patriam stable MF API,
succession, storage and configuration contracts. Upstream's new external usage-reporting feature
is intentionally omitted, with no new telemetry settings or operator schema change.

### First Time Installation

1. Build this fork from source with the maintained Medieval Factions API and Heraldry API available
   as described in `pom.xml`; upstream download jars do not contain the Patriam integration.
2. Place the jar in the `plugins` folder of your server.
3. Restart your server.

### Dependencies

This plugin depends on [Medieval Factions](https://github.com/Dans-Plugins/Medieval-Factions) in order to work.

**Upstream release compatibility:** Fiefs v1.2.1 was enabled against [Medieval Factions](https://github.com/Dans-Plugins/Medieval-Factions) 11.0.0 by the [dependents gate](https://github.com/Dans-Plugins/release-gates/actions/runs/44231793917) before Medieval Factions 11.0.0 was published.

**Other Medieval Factions expansions:** [Currencies](https://github.com/Dans-Plugins/Currencies) (faction currencies), [Democracy](https://github.com/Dans-Plugins/Democracy) (elections), [Bluemap_MedievalFactions](https://github.com/Dans-Plugins/Bluemap_MedievalFactions) (claims on a BlueMap web map). All of them are listed in the [Medieval Factions README](https://github.com/Dans-Plugins/Medieval-Factions#expansions).

## Usage

### Documentation

- [User Guide](USER_GUIDE.md) – Getting started and common scenarios
- [Commands Reference](COMMANDS.md) – Complete list of all commands
- [Configuration Guide](CONFIG.md) – Detailed configuration options

### Wiki & Additional Resources

- [Wiki Guide](https://github.com/Dans-Plugins/Fiefs/wiki/Guide)
- [FAQ](https://github.com/Dans-Plugins/Fiefs/wiki/FAQ)

## Support

You can find the support Discord server [here](https://discord.gg/xXtuAQ2).

### Experiencing a bug?

Please fill out a bug report [here](https://github.com/Dans-Plugins/Fiefs/issues/new?template=bug_report.md).

- [Known Bugs](https://github.com/Dans-Plugins/Fiefs/issues?q=is%3Aopen+is%3Aissue+label%3Abug)

## Contributing

- [CONTRIBUTING.md](CONTRIBUTING.md)
- [Notes for Developers](https://github.com/Dans-Plugins/Fiefs/wiki/Developer-Notes)

## Testing

### Build Verification

Linux / macOS:

    mvn clean package

Windows:

    mvn clean package

If you see `BUILD SUCCESS`, the project has built successfully. `mvn clean package` also runs the JUnit test suite under `src/test/`.

## Development

### Live holder notifications

The Patriam fork publishes `dansplugins.fiefs.externalapi.FiefHolderChangedEvent` after complete
live creation, grant, transfer, revocation, succession and removal operations. It carries the stable
fief UUID and previous/current nullable holder UUIDs. Listeners see the applied membership, holder,
heir and dirty state; removal also finishes claim cleanup before publication. Refusals, unchanged
holders, vacant creation/removal, startup loading and direct low-level setters do not announce grants.

The notification is noncancellable and delivered on the main thread. It describes LIVE owner state,
**not a durable-save acknowledgement**: dirty records are persisted separately. A delayed event may
describe an older transition, so consumers must reread current ownership. Listener or scheduler
failure does not undo the completed mutation. PatriamMFAddon uses this signal to refresh cosmetic
titles for affected online holders without sweeping the whole server.

Owner verification includes actual Fiefs command/service execution on MockBukkit, complete-state
observations, refusal silence, parent-faction removal controls, deferred main-thread delivery and
startup/shutdown behavior. These checks do not claim native Minecraft client acceptance.

### Building the Plugin

1. Clone the repository: `git clone https://github.com/Dans-Plugins/Fiefs.git`
2. Build the plugin: `mvn clean package`
3. The compiled JAR will be in the `target/` directory.

### Manual Testing

1. Build the plugin with `mvn clean package`.
2. Copy the JAR from `target/` into your test server's `plugins/` folder.
3. Start or restart the server.

## Authors and Acknowledgement

### Developers

| Name | Main Contributions |
|------|--------------------|
| Daniel Stephenson | Creator |

This plugin was requested by Laughingspade.

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE) (GPL-3.0).

You are free to use, modify, and distribute this software, provided that:

- Source code is made available under the same license when distributed.
- Changes are documented and attributed.
- No additional restrictions are applied.

See the [LICENSE](LICENSE) file for the full text of the GPL-3.0 license.

## Project Status

This project is in active development.

### bStats

You can view the bStats page for the plugin [here](https://bstats.org/plugin/bukkit/Fiefs/12743).


### Optional Patriam feature page

With PatriamWelcome 2.1.1, **Holdings** shows current owner status and the same permission-filtered command help used in chat, with separate staff pages. Only your current fief in your current realm is projected, including holder/member status, claimed chunks and the native land allowance. No foreign roster or loaded chunk lookup is added.

Welcome remains optional: only the guarded adapter links its API, and its service is withdrawn before owner shutdown. Each navigation and action requests current authority again. Parameterized help is documentation; fixed actions retain the owner command’s execution checks. No configuration or gameplay storage schema changes.
