Music And Artist Information plugin for the Squeezebox ecosystem
====

This plugin for Logitech Media Server and the Squeezebox ecosystem provides additional information for your music collection: biographies, album reviews, credits, related artists etc.

The information presented by this plugin are sourced from:
* [Wikipedia](https://wikipedia.org)
* [Last.fm](https://last.fm)
* [Discogs](https://discogs.com)
* [MusicBrainz](https://musicbrainz.org)


## Experimental Mosaicly fork

This development fork adds **Mosaicly (album artwork)** to the Artist portrait
source setting. It is an experimental local deployment, not an upstream release.
Versions 1.30.1.2 and later use the independent `MusicArtistInfoMosaicly`
plugin identity. The earlier 1.30.1.1 package shared the upstream identity
and must not be installed alongside another copy of MusicArtistInfo.
Mosaicly generation has been tested on Linux with
Lyrion 9.1.1, EV, GNU timeout/prlimit and cgroup v2. Other platforms and versions
are not validated for generation.

- Online retains the original online artist picture importer.
- Mosaicly generates eligible missing main-artist portraits from local album
  artwork after authenticated completion of a supported full-library scan.
  The importer must be enabled. Native local artist artwork takes precedence,
  existing portraits are preserved, and work is sequential and resource-gated.
- None disables automatic artist portrait generation without disabling native
  local artwork. Album-cover lookup and other importer options remain separate.

Changing the source does not initiate a scan or replace existing portraits.
Use an ordinary library rescan to fill missing portraits; an explicit Clear
Library and Rescan rebuilds associations using the selected source. Back up
the library and plugin settings before a rebuild. Playlist-only scans do not
authorize Mosaicly generation.

The MVP retains unreferenced generated JPEGs in the server cache after a full
rebuild. There is no automatic garbage collection yet. Do not delete referenced
files or unresolved worker/publication reservations. Candidate traversal is
deliberately paced; large libraries may take time even before the first worker
starts. Resource admission is a conservative heuristic, not an OOM guarantee.

## Installation, coexistence and switching

For local installation use a versioned ZIP with `install.xml` at its root
and a repository XML entry naming `MusicArtistInfoMosaicly` with the ZIP
SHA-1. Verify a separate SHA-256 checksum and pin the source revision.
Back up the library and preferences. The fork has its own preference
namespace; original preferences are not automatically copied.

The original MusicArtistInfo takes precedence whenever installed and enabled.
The fork can remain installed but its operational server and scanner modules
are inactive. If the original is absent or installed but disabled, the fork
can activate on restart. Lyrion may still list the inactive fork as enabled
in Manage Plugins. Configure an active fork under **Settings > Advanced >
Music and Artist Information (Mosaicly)**. The Manage Plugins settings
shortcut is omitted to avoid a broken link while the fork is inactive.

For repository-managed installations, deselecting a plugin in Manage Plugins
uninstalls it on restart; it does not simply disable it. To use Mosaicly,
install the fork, remove the original through Manage Plugins and restart.
To return to the original, reinstall it and restart; the fork will yield
precedence automatically. Apply each change once and complete the requested
restart before making further plugin changes. Refresh the browser after
restart; the pre-restart display can be misleading. A pending install may
not appear in either list until restart.

Switch only when library scanning and Mosaicly generation are idle and
there is no unresolved worker or publication reservation. An idle scanner
alone is not proof that Mosaicly generation has finished. If ownership or
publication state is uncertain, stop and investigate rather than switching.
Do not remove reservation files to force a switch. No crash-safe automatic
handover to the original is claimed. Controlled switching has been validated
on Linux Lyrion 9.1.1; other environments are not yet validated.

Existing portrait associations and generated files are retained by the
validated switch. Neither installation nor switching automatically initiates
a scan or replaces existing portraits. Select the desired source in the
active fork's settings before requesting a supported scan. Keep backups and
control automatic updates during local development.
