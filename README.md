<div align="center">

# PTC Windchill PLM Desktop Client: BOM, CAD Vaulting & Change Workflows for Windows

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://madax-wrld.github.io/ptc-windchill/)

[![channel](https://img.shields.io/badge/CHANNEL-MAINTAINED-2ea44f?style=flat&labelColor=0d1117)]() [![score](https://img.shields.io/badge/SCORE-4.5%2F5-f59e0b?style=flat&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/PULLS-93K-2ea44f?style=flat&labelColor=0d1117)]() [![license](https://img.shields.io/badge/LICENSE-X11-34b759?style=flat&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/POWERSHELL--7-INSTALLER-1a7f37?style=flat&labelColor=0d1117)]()

</div>

---

PTC Windchill is a Windows desktop client that connects engineering and manufacturing teams to a centralized product lifecycle management server, delivering revision-safe control over CAD models, bills of materials, and controlled documents. The application combines a locally cached workspace with CAD integrations for Creo and SOLIDWORKS, a BOM navigator with effectivity tracking, and server-defined change workflows for requests and notices. Document control enforces lifecycle states on specifications, drawings, and PDFs, while indexed attribute and full-text search surface objects across the repository. A command-line helper and a worker daemon extend the client to scripted batch operations and server-dispatched jobs such as visualization publishing and file replication.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Controlled Workspace** — mounts a server connection as a local folder tree with per-file check-in and check-out state tracked across sessions.
- **CAD Data Management** — wraps save and open operations for Creo and SOLIDWORKS so each iteration is captured as a versioned, revision-safe object.
- **BOM Navigator** — expands and edits bill-of-materials structures with effectivity dates, occurrence links, and parent-child traversal.
- **Change Workflows** — submits change requests and change notices through server-defined workflow templates with approval routing.
- **Document Control** — uploads and links specifications, drawings, and PDFs to objects with lifecycle state enforcement at every transition.
- **Repository Search** — queries indexed attributes, full text, and saved searches across the complete product data repository.
- **Batch Operations** — runs check-in, download, and data load jobs through the command-line helper for scripted and scheduled work.
- **Worker Daemon** — executes server-dispatched jobs such as visualization publishing and file replication on a dedicated background service.
- **Multi-Server Profiles** — switches between connection profiles per workspace, allowing parallel engagement with multiple Windchill endpoints.
- **Transfer Diagnostics** — exposes per-file transfer logs and configurable verbosity for tracing latency and connectivity issues.

## How it works

PTC Windchill operates as a client-server PLM environment. The Windows desktop client connects to a Windchill server and presents the remote repository as a local workspace tree, so engineering teams interact with server-managed product data through standard file and folder operations while the server enforces revision, lifecycle, and access rules.

**Workspace and vault synchronization.** Each workspace is bound to a server connection profile. On connect, the client reconciles the local cache against server object state, downloading metadata for tracked objects and fetching file content on demand. Check-out places a write lock on the object and materializes the file locally; check-in uploads the modified content, creates a new iteration, and releases the lock according to the configured check-in option.

**CAD data capture.** The Creo and SOLIDWORKS connectors intercept save and open operations inside the CAD application. Each save is registered as a versioned object with attribute extraction and dependency tracking, so assembly references and drawing relationships remain consistent across iterations. The connector resolves conflicts by comparing local and server iteration state before permitting an upload.

**BOM management.** The BOM navigator reads structure data from the server and renders part-to-part occurrence links with effectivity dates. Edits are staged locally and committed as a single transaction, with server-side validation of part revisions and unit-of-measure consistency before the structure is updated.

**Change workflows.** Change requests and change notices are submitted against server-defined workflow templates. The client polls workflow state and surfaces pending tasks, approvals, and routing decisions; each transition is recorded server-side, and object lifecycle states advance only when the workflow reaches the corresponding gate.

**Document control.** Controlled documents are uploaded through the workspace or linked to existing objects. Lifecycle state enforcement prevents edits to released content, and the server maintains the revision history and file relationships for each document.

**Command-line helper and worker daemon.** The command-line helper authenticates against the same server endpoint and executes batch check-in, download, and data load operations, returning deterministic exit codes for scripting. The worker daemon runs as a background service, receiving server-dispatched jobs such as visualization publishing and file replication, and reports completion back to the server queue.

## Compatibility

PTC Windchill targets the Windows desktop environment and is validated against the following platform matrix. The client is a native 64-bit application; 32-bit Windows installations are not supported. Minimum and recommended configurations are listed below, along with the server-side releases the client is certified to communicate with.

| Component | Minimum | Recommended |
|-|-|-|
| Operating system | Windows 64-bit (build 17763) | Windows 23H2 or later |
| Processor | Quad-core 2.5 GHz | 8-core 3.0 GHz or faster |
| Memory | 8 GB RAM | 16 GB or more |
| Display | 1366 x 768 | x 1080, dual monitor |
| Storage | 20 GB available on system drive | 40 GB SSD plus network share |
| Server release | Windchill 12.1.x | Windchill 13.0.x with current CSP patch |
| Network | TLS 1.2 over HTTPS | TLS 1.3 over HTTPS |

**Client/server release alignment.** The desktop client negotiates its protocol version with the Windchill server at connection time. Mixed-version deployments are supported within a single major release line; the client refuses to connect to a server whose release predates the oldest certified version listed above. Administrators should confirm the server CSP patch level before rolling out client updates.

**CAD connector compatibility.** The Creo and SOLIDWORKS connectors are version-locked to their host CAD releases. Each connector build declares the supported CAD range in its manifest, and the client surfaces a warning when the detected CAD release falls outside that range. Connector and client must run at the same elevation level to register correctly.

**Workspace cache sizing.** The default local cache allocation of GB is sufficient for typical part and drawing workflows but should be increased for large assembly structures. Cache size is configurable per workspace and is pruned automatically when the configured threshold is reached; pruning never removes objects that remain checked out.

**Server connection profiles.** Multiple server endpoints may be defined under `%PROGRAMDATA%\PTC\Windchill\wt\config\`, allowing a single client installation to serve engineering groups that operate against separate Windchill instances. Profile selection is scoped per workspace, and credentials are resolved independently for each profile.

**Worker daemon prerequisites.** The worker daemon requires read/write access to the configured staging share and an open outbound connection to the server on the standard HTTPS port. On shared workstations, autostart at login may be disabled and the daemon launched on demand; queued visualization and replication jobs are retained until the daemon next runs.

**Command-line helper environment.** The helper executable runs under the same supported Windows versions as the desktop client and honors the credential store at `%USERPROFILE%\.windchill\`. Batch scripts that invoke the helper should target PowerShell 5.1 or later; the helper emits structured exit codes suitable for conditional logic in automation pipelines.

**Update channels.** Client patches are delivered through the Stable and Early channels. The Early channel exposes pre-release builds for pilot groups; production engineering workstations should remain on Stable unless a specific fix has been validated internally. Channel selection is stored per machine and applies to all users on that host.

## FAQ

### How does the desktop client differ from the browser client?

The desktop client runs a local workspace with a file cache and native CAD integrations, enabling check-in and check-out of CAD assemblies. The browser client offers read-only review and approval flows without on-disk caching, making it suited to stakeholders who only need to inspect released objects.

### Can multiple workspaces point at different servers?

Yes. Connection profiles stored under `%PROGRAMDATA%\PTC\Windchill\wt\config\` allow several server endpoints, and the client switches between them per workspace. Each profile keeps its own credentials, cache scope, and default check-in option, so switching environments does not disturb the state of another workspace.

### What happens to files when a workspace is deleted?

Local cached copies are removed from `%LOCALAPPDATA%\PTC\Windchill\Cache\`, but checked-in objects remain on the server and can be re-downloaded on demand. Any file still checked out locally is reported at deletion time, and the client prompts to undo the check-out before clearing the cache.

### Does the client support batch check-in and automated data loads?

Yes. The command-line helper accepts `-ci`, `-co`, `-dl`, and `-b` flags for scripted operations, and batch files can chain multiple actions against a selected workspace. Exit codes distinguish authentication, connectivity, and lock conflicts so scheduled jobs can branch on failure type.

### Which CAD applications are supported through the connectors?

The build ships connectors for Creo and SOLIDWORKS that wrap save and open operations so each iteration is captured as a versioned object. Connector versions must match the installed CAD release, and the add-in must be enabled in the CAD application's options before the Windchill menu appears.

### How is revision control enforced across engineers?

Every check-in creates a versioned object under a single controlled workflow, and lifecycle state changes are governed by server-defined templates. The BOM Navigator and Document Control modules enforce effectivity dates and lifecycle state so that released structures cannot be edited without a change request or change notice.

### What diagnostics are available when transfers behave unexpectedly?

Client, worker, and transfer logs are written to `%LOCALAPPDATA%\PTC\Windchill\Logs\`, and the log level can be raised to Debug through Preferences or the `-log` helper flag. The Debug level should be enabled only while diagnosing a specific transfer, since it increases log volume and I/O overhead.

### Can the worker daemon be disabled on shared machines?

Yes. Worker daemon autostart is a per-machine preference and can be turned off on shared workstations to conserve resources, with the daemon then started on demand from Services. Queued visualization and replication jobs remain on the server until a daemon processes them.

## License

PTC Windchill is distributed under the MIT License, a permissive licensing model that grants unrestricted rights to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software. The license imposes only minimal conditions: the original copyright notice and permission notice must be included in all copies or substantial portions of the software, and the software is provided "as is" without warranty of any kind, whether express or implied.

For engineering organizations deploying the desktop client across managed Windows environments, the MIT License permits internal redistribution, integration into proprietary toolchains, and modification of the client source to accommodate site-specific workflows. There is no copyleft obligation, no requirement to disclose derivative source code, and no restriction on commercial deployment alongside the Windchill server platform.

The full license text accompanies the distribution in the repository root and governs all use of the PTC Windchill desktop client. Redistributions in binary form must reproduce the copyright notice and this license in the documentation or other materials provided with the distribution. Contributors submitting changes do so under the same terms, and no separate contributor license agreement is required.

For compliance purposes, administrators should retain a copy of the license notice in any internal package or deployment artifact derived from this project. Questions regarding licensing scope may be directed to the project maintainers through the issue tracker.