# SphereVL Wiki

Welcome to **SphereVL**, the Project S.P.H.E.R.E. virtual laboratory and control-room application.

SphereVL provides an interactive environment for exploring simulated laboratory workflows, instrument displays, chamber inspection, spatial exploration, and experiment records.

> **Simulation notice:** SphereVL is an educational simulation. Generated readings and modeled behavior are not physical measurements and do not establish experimental validation of LOC-1 or a location-dependent physical effect. Readiness indicators describe simulation conditions—not scientific confirmation.

## Project Links

| Resource | Link |
|---|---|
| Virtual laboratory | [Launch SphereVL](https://lab.spheredesci.org) |
| Application repository | [sphere-control-room-v2](https://github.com/cssofny2/sphere-control-room-v2) |
| Bug reports and feature requests | [GitHub Issues](https://github.com/cssofny2/sphere-control-room-v2/issues) |
| Proposed code changes | [Pull Requests](https://github.com/cssofny2/sphere-control-room-v2/pulls) |
| Project milestones | [Milestones](https://github.com/cssofny2/sphere-control-room-v2/milestones) |

## Documentation Status

This wiki describes documented project capabilities and development goals. Its initial feature baseline comes from project planning documents updated October 5, 2026.

It is not a current deployment audit. Features implemented in a development branch or pull request are not necessarily available in the live application.

Maintainers should update operating instructions after releases and identify the release or commit against which they were verified.

## Contents

- [Getting Started](#getting-started)
- [Workspace](#workspace)
- [3D Chamber](#3d-chamber)
- [Experiments and Data](#experiments-and-data)
- [Troubleshooting](#troubleshooting)
- [Reporting Bugs](#reporting-bugs)
- [Contributing](#contributing)
- [Development Roadmap](#development-roadmap)
- [Release Documentation](#release-documentation)

## Getting Started

### Your First Session

The following is a suggested introductory workflow. Exact controls may differ between deployed versions.

1. Open [SphereVL](https://lab.spheredesci.org).
2. Follow the startup wizard and review the available status indicators.
3. Explore the instrument views and 3D Chamber.
4. Use training mode to become familiar with the workflow.
5. Run a short simulated experiment using the available controls.
6. Review the resulting displays and records.
7. Export important results before refreshing or resetting the application.

### Documented Capabilities

The project documentation describes:

- A startup wizard
- Instrument views
- A command palette
- Training and challenge modes
- Spatial exploration
- Chamber inspection
- CSV and JSON exports
- Reduced-motion controls

Availability and behavior should be checked against the deployed version.

## Workspace

The documented workspace improvements include:

- A compact header and status strip
- A collapsible and resizable operations journal
- Instrument focus/fullscreen controls
- Tablet navigation drawers
- Larger primary controls

The core workspace improvements shipped in PR #4. The foundation backlog separately identifies remaining accessibility, persistence, and release-acceptance checks.

### Protecting Your Session

Do not assume data is durably saved simply because it appears in the interface.

The October 5, 2026 baseline documented in-memory records, a 200-record cap, replacement of active records when starting a scan, and notebook loss on reload. Persistent save/restore and run archives were separate development workstreams.

Until your deployed version explicitly documents and confirms durable saving:

- Export important results before refreshing.
- Export results before resetting the application.
- Preserve records before starting another run.
- Keep downloaded exports outside the application.

## 3D Chamber

### Purpose

The 3D Chamber provides a visual inspection surface for the simulated laboratory.

Chamber inspection is a documented capability. Additional rendering polish and linked component selection are development goals rather than guarantees of current functionality.

### Assemblies Controls

The table below describes intended behavior for documentation and testing. Maintainers should confirm the precise rules against the implementation.

| Control | Intended behavior |
|---|---|
| Hide | Remove the targeted assembly from the visible scene |
| Isolate | Make the targeted assembly easier to inspect by suppressing unrelated assemblies |
| Ghost | Apply the intended translucent appearance to the targeted assembly |

### Reported Assemblies Issue

**Reported:** October 7, 2026  
**Affected area:** 3D Chamber → Assemblies → Hide / Isolate / Ghost  
**Verification status:** User-reported; not independently reproduced for this documentation  
**Issue number:** Not recorded in this wiki

Reported symptoms:

- Controls respond sluggishly.
- Some actions produce an incorrect visual result.
- Some clicks produce no visible change.

No confirmed technical cause or verified fix is documented here.

### Proposed Verification Checklist

- A single click applies the intended action to the correct assembly.
- Control state and rendered visibility remain consistent.
- Switching modes does not leave stale scene states.
- Repeated interactions do not become progressively slower.
- Behavior is checked with the simulation idle and running.
- Test results include the browser, device, deployment, and assembly name.

Record measured delays when possible rather than relying only on terms such as “slow” or “sluggish.”

## Experiments and Data

### Experiment Workflow

The project documentation describes experiment-management features, a 5×5 training scan, custom scan planning, instrument views, and CSV/JSON exports.

The foundation backlog treats the following as distinct concerns:

- Scan-plan validation
- Execution and cancellation
- Stop/restart behavior
- Repeat acquisition
- Persistence
- Analysis correctness

A successful demonstration of one scan path does not prove that all paths handle stopping, restarting, background tabs, or repeated acquisitions correctly.

### Interpreting Results

Keep these categories separate:

| Category | Meaning |
|---|---|
| Model assumptions | Relationships and parameters defined by the simulation |
| Simulated readings | Values generated during a simulated run |
| Analysis | Calculations or summaries derived from recorded values |
| Physical measurements | Data obtained from real instruments, not established by the simulation |

Real-hardware control and a physical-instrument adapter layer are not part of the documented foundation scope.

### Uncertainty and Repeat Statistics

Do not describe uncertainty values or repeat statistics as experimentally established unless their derivation is documented.

The reviewed baseline included fixed uncertainty and repeat-summary fields. Computed statistics, actual repeat acquisition, per-position grouping, and assumption disclosure were identified as additional implementation work.

### Exports

CSV and JSON export are documented capabilities.

Validated JSON import, complete provenance coverage, durable run archives, and export/analysis parity are separate backlog items. Do not assume that an exported file can be imported unless your deployed version explicitly supports that workflow.

### Reproducibility Checklist

Where available, preserve:

- Application version or commit
- Deployment URL
- Run identifier
- Simulation settings
- Model version
- Scan coordinates and ordering
- Random seed
- Repeat count
- Exported records
- Notes about faults, interruptions, and exclusions

This checklist reflects project provenance goals. It does not mean that every field is present in every current export.

## Troubleshooting

When a feature behaves unexpectedly:

1. Record the deployment URL and application version, if available.
2. Note whether the simulation was idle or running.
3. Write down the exact actions that led to the problem.
4. Capture the affected controls and visible result.
5. Export important data before refreshing or resetting.
6. Check existing GitHub issues for a matching report.
7. Open a new issue if the problem is not already tracked.

Include browser console errors if available, but review logs and screenshots for credentials or private information before sharing them.

Avoid assuming a technical cause solely from a visible symptom.

## Reporting Bugs

Submit defects through [GitHub Issues](https://github.com/cssofny2/sphere-control-room-v2/issues).

### Suggested Title Format

```text
Affected area: specific failure or unexpected behavior
```

Example:

```text
3D Chamber: Assemblies Hide, Isolate, and Ghost controls respond slowly or fail to update
```

### Bug Report Template

```markdown
## Summary
Describe the problem and the affected feature.

## Steps to reproduce
1. Open the application.
2. Navigate to the affected section.
3. Perform the action.
4. Observe the result.

## Expected behavior
Describe what should happen.

## Actual behavior
Describe what happened instead.

## Frequency
Always, intermittent, or observed once.
Include a reproduction rate if measured.

## Environment
- Deployment URL:
- Application version or commit:
- Browser and version:
- Operating system:
- Device:
- Simulation idle or running:
- Affected assembly or component:

## Evidence
Attach screenshots, a recording, or relevant console output.

## Impact
Explain which workflow is affected and whether a workaround exists.
```

### Suggested Labels

Use existing repository labels whenever possible.

| Label | Suggested use |
|---|---|
| `bug` | Existing behavior does not work correctly |
| `performance` | Slow interactions or rendering delays |
| `3d-chamber` | Problems affecting the chamber view or assembly controls |
| `documentation` | Missing or incorrect documentation |
| `enhancement` | Proposed new functionality |

These are suggested label names, not a verified inventory of repository labels.

## Contributing

### Proposed Development Workflow

1. Identify or open an issue defining the problem.
2. Create a focused branch.
3. Implement the smallest relevant change.
4. Add or update regression tests.
5. Run the repository’s documented checks.
6. Open a pull request linking the issue.
7. Record test results and remaining limitations.
8. Verify the deployed result before describing the change as released.

A passing preview build, a merged pull request, and a verified production deployment are separate events.

### Contribution Expectations

- Keep changes focused on the issue being addressed.
- Separate bug fixes from unrelated refactoring where practical.
- Document visible behavior changes.
- Include reproduction steps for corrected defects.
- Preserve clear simulation labeling.
- Do not present generated readings as physical evidence.
- Identify tests that were not performed.
- Update documentation when operating instructions change.

## Development Roadmap

The following workstreams come from the foundation backlog. They are planning priorities—not a claim that every item remains unimplemented today.

| Workstream | Objective |
|---|---|
| Experiment execution | Validated plans, reliable cancellation, and consistent command ownership |
| Simulation provenance | Clear assumptions, readiness wording, and truthful result/export labels |
| Workspace usability | Complete acceptance checks for the compact shell and focus controls |
| Persistence | Durable records, session recovery, archives, and validated import/export |
| Repeatability and analysis | Actual repeat acquisition, grouping, computed statistics, and analysis parity |

### Later Improvements

The ranked upgrade document proposes:

- Rendering isolation and performance profiling
- Faster initial loading
- Accessibility improvements
- Clearer chamber visuals
- Adaptive rendering quality
- Stronger diagnostics
- More informative analysis and visualization

Cloud collaboration and real-instrument integration are later possibilities, not documented foundation capabilities.

### Performance Policy

Measure interaction delays and rendering behavior before committing to a broad rewrite.

Historical asset-size observations and old simulation-timing descriptions should not be reused as current performance measurements.

## Release Documentation

For each release, record:

- Release date
- Version or commit
- Deployment affected
- Features and fixes delivered
- Verification performed
- Known limitations
- Linked issues and pull requests

### Launch Milestone

The proposed launch milestone title is:

```text
lab.spheredesci.org now live
```

This documentation does not confirm that the milestone has been created in GitHub.

## Maintaining This Wiki

After a release:

1. Verify operating instructions against the deployed application.
2. Update feature availability and known limitations.
3. Link resolved problems to their issues or pull requests.
4. Distinguish implemented, merged, and deployed work.
5. Record the version or commit used for verification.

Keep documentation accurate, practical, and explicit about the difference between simulation, analysis, and physical evidence.
````