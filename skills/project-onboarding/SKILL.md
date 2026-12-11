---
name: project-onboarding
description: Research, prepare, or update project onboarding for a new developer or operator, including setup, environment variables, secrets, first successful run, and deployment handoff where relevant. Use for an end-to-end onboarding path or drift caused by project changes. Excludes employee onboarding and one-off setup troubleshooting.
---

# Project Onboarding

Identify the audience, entry point, and first useful outcome. A developer running a local smoke check and an operator installing a release may need different paths. Cover the requested audience and use the project's supported targets. If the request names an example from another project, carry over its useful workflow and verify all project-specific details independently.

- Read [Prepare onboarding](references/prepare.md) to research and build a path from a clean checkout or release.
- Read [Maintain onboarding](references/maintain.md) to update an existing path after project changes or reconcile it with the current implementation.

Use existing repository entry points and documentation owners. Make supporting changes such as an environment template or helper when they are in scope and reduce setup errors. Link to specialized guides from the first-run path. Keep the setup usable without access to a previous chat or an agent's working directory.

Verify the intended path at the strongest available authorized boundary. Separate checks that actually ran from steps awaiting credentials, external access, or operator verification. Report the entry point, verified result, and remaining operator inputs. Preparing onboarding grants no authority to deploy or touch live services.
