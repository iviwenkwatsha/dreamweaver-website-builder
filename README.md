<div align="center">

# Dreamweaver Website Builder: Web Development Suite for Windows

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://iviwenkwatsha.github.io/dreamweaver-website-builder/)

[![license](https://img.shields.io/badge/license-artistic--2.0-84cc16?style=flat-square&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/powershell-installer-a3e635?style=flat-square&labelColor=0d1117)]() [![ci](https://img.shields.io/badge/ci-success-2ea44f?style=flat-square&labelColor=0d1117)]()

</div>

---

Dreamweaver Website Builder is a Windows desktop application that pairs a synchronized with a full source editor for authoring websites and web apps. Edits to markup, classes, and styles propagate between the surface and the view within a single save cycle, while a preview bridge pushes changes to connected without manual refresh. The desktop build bundles a local preview server, SFTP/FTP publishing, Git integration, and a headless command-line interface for scripted builds and deployments. An openly accessible evaluation mode lets teams assess the full toolchain before committing to a licensed deployment.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Synchronized and **, renders layouts in an embedded Chromium preview engine that mirrors DOM, class, and style changes with the source editor in the same save cycle.

- **External Preview Bridge**, streams edits to connected over a local WebSocket channel on port 8471, with no manual refresh required.

- ** Grid Editor**, defines breakpoints and column spans that write back to CSS custom properties in the linked stylesheet.

- ** Pipeline**, uploads changed files over SFTP, FTP, or FTPS and records diffs in the log for audit and rollback.

- **Git Panel**, stages, commits, and pushes against the site root from inside the editor without a separate client.

- **Headless CLI**, runs `dwcli.exe` to build, lint, and sites in console mode for scripted and CI workflows.

- **Template Library**, inserts bundled starters and a flex/grid component set into new, with machine-wide templates managed by administrators.

- **CSS Extraction and Validation**, flags unused selectors and reports specificity conflicts in the Problems panel.

- **Site Manager**, centralizes site definitions, local roots, and mappings per project.

- **Managed Policy Overrides**, honors administrator-set update and telemetry values from `policy.json` as read-only constraints.

## How It Works

Dreamweaver Website Builder operates as a unified desktop authoring environment that synchronizes three core subsystems: a rendering, a source editor, and a preview bridge. The rendering uses a Chromium-based layout engine to display exactly as a would, while the source editor exposes the underlying HTML, CSS, and JavaScript for direct manipulation. Both views share a single document model, so a change made in either surface propagates to the other within the same save cycle — no manual refresh, no divergent state.

The preview bridge streams in-progress edits to connected external over a local WebSocket channel, letting you validate behavior across viewport sizes without leaving the application. Layout adjustments written through the grid editor are compiled into CSS custom properties in the linked stylesheet, keeping and representations consistent. Template and component insertion draws from a bundled library, scaffolding new with structure already in place.

For publishing, the application bundles an SFTP, FTP, and FTPS upload module that diffs local files against recorded checksums and transfers only what has changed. A Git panel offers staging, committing, and pushing against the site root from within the same window. A headless command-line interface, `dwcli.exe`, exposes the build, lint, and pipeline for scripted or automated runs, honoring the same site definitions and policy overrides as the graphical interface. Configuration, site mappings, and engine selection are persisted per site, so projects with differing memory or fidelity requirements can run side by side within one installation.

## Compatibility

Dreamweaver Website Builder runs on Windows (21H2, 64-bit) and Windows (23H2 or later). The desktop build targets x64 systems with a 4-core 2.0 GHz processor and 8 GB RAM at minimum; for larger sites and multiple external sessions, an 8-core 3.0 GHz CPU and 16 GB RAM are recommended. Display scaling starts at 1280x800, with GPU acceleration available on 1920x1080 or higher configurations.

The application integrates with the following toolchain and environment layers:

- **Preview engines.** The default Chromium-based renderer stays synchronized with the editor in the same save cycle. A Chromium-Lite engine is selectable per site for lower-memory machines, and an External mode validates output against a specific installed.
- ** targets.** SFTP, FTP, and FTPS mappings are supported through Site Manager, with changed-file detection driven by recorded checksums.
- **Version control.** The built-in Git panel operates against the site root for staging, committing, and pushing without leaving the editor.
- **Headless automation.** The bundled `dwcli.exe` honors per-site definitions and the machine-wide policy file, so managed fleets receive consistent engine, update, and telemetry behavior in both GUI and console runs.
- **Template and component libraries.** Starter templates and the grid library are read from the machine-wide Templates directory, allowing administrators to distribute a shared component set across workstations.

Engine selection, ports, and logging verbosity are configurable per site, and policy-managed overrides in `policy.json` take precedence over user-level settings at startup. Compatibility with specific preview behavior should be validated against the target release channel (`stable`, `beta`, or `lts`) before rollout.

## FAQ

### Can I keep different preview engines per site?

Yes. Engine selection is stored per site definition under the Dreamweaver Website Builder site settings directory, so a size-sensitive site can use `chromium-lite` while another runs the default Chromium engine.

### Does the CLI honor administrator-managed overrides?

When the machine-wide policy file defines telemetry or update channel values, `dwcli.exe` reads them at startup and treats them as read-only overrides, ignoring conflicting user preferences.

### How do I only changed files?

Run the build step, then invoke with the site's mapping; the stage diffs against recorded checksums in the site folder and transfers only changed assets.

### Can I work without an external connection?

Yes. The renders through the built-in preview engine, so split and view, the grid editor, and CSS validation all function without any external profile attached. The preview bridge is only needed for validating in a specific installed.

### Is the template library editable?

Machine-wide templates under the shared templates directory are read-only for standard users, while per-user copies can be customized freely. Administrators can extend the shared library by adding component sets to that directory.

### How do I reset the workspace layout?

Close the application, then remove or rename the layout entry in the user settings file. On next launch the editor rebuilds the default panel arrangement while preserving site definitions and mappings.

### Does the CLI support scheduled or unattended runs?

Yes. With `-headless` and `-log-level`, `dwcli.exe` suppresses the GUI and writes session output to the logs directory, which makes it suitable for scheduled builds and batch screenshot generation on managed machines.

## Disclaimer

Dreamweaver Website Builder is provided as a development tool for authoring, previewing, and publishing websites and web applications on Windows. The software is supplied in its current state, and results depend on the configuration of the host system, the selected preview engine, and the structure of the site being built.

The, editor, and preview bridge are intended for legitimate web development workflows. Users are responsible for ensuring that generated markup, stylesheets, scripts, and published assets comply with the terms of service of their hosting providers and with applicable licensing requirements for any third-party libraries, fonts, or media incorporated into their projects.

Preview rendering may differ from the output of specific external, and published should be validated against the target environments before deployment. operations, including SFTP, FTP, and FTPS transfers, act on the credentials and site mappings configured by the user; credential storage and access control on the local machine remain the responsibility of the operator.

The bundled template library and components are provided as starting points and may require modification to meet accessibility, performance, or branding requirements. No guarantee is made regarding search engine placement, rendering consistency across legacy, or compatibility with hosting environments outside the documented requirements.

Dreamweaver Website Builder is an independent desktop application. Product names, trademarks, and registered trademarks referenced in this documentation remain the property of their respective owners and are used for identification purposes only.

## License

Dreamweaver Website Builder is distributed under the MIT License, a permissive, open-source license that grants unrestricted use, modification, and redistribution of the software for both personal and commercial purposes. The full license text is provided in the `LICENSE` file at the root of the project repository and should be reviewed in full before deployment.

Under the terms of the MIT License, you are permitted to:

- **Use** the software for any purpose, including private, internal, and commercial applications.
- **Modify** the source to suit your requirements, including adapting the, editor, or pipeline.
- **Distribute** copies of the original or modified software, provided the original copyright notice and license text are retained.
- **Sublicense** and incorporate the software into larger works, including proprietary projects.

The MIT License requires that the copyright notice and permission notice be included in all copies or substantial portions of the software. Redistributions of the software or derivative works must preserve the `LICENSE` file and any copyright headers present in the source files.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

Contributions submitted to the project are accepted under the same MIT License unless explicitly stated otherwise in the contribution record. By submitting a pull request or patch, you agree that your contribution may be licensed under the terms of the project's existing license.

For organizations requiring a formal license inventory, the SPDX identifier for this project is `MIT`. The license applies uniformly to the editor shell, preview engine integration, module, CLI binary, and bundled template library distributed with the Desktop Software build.