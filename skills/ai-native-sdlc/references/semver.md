# Semantic versioning for delivered software

Apply [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) to versioned software delivered through this workflow. These are the rules of this workflow on top of it.

- Inspect repository release policy, public API, manifests, changelog, and published versions first, and reuse existing release tooling. A small non-release edit does not require a version bump, new release files, or a release pipeline.
- If the project explicitly uses another scheme, report the conflict and ask before migrating it; do not silently relabel CalVer or change external API identifiers.
- Classify the complete release since its published baseline, not just the latest commit, using the highest required bump.
- Follow the project's documented `0.y.z` convention; propose minor bumps for additions/breaks and patch bumps for compatible fixes if none exists. Do not present that convention as a SemVer requirement or silently declare `1.0.0`.
- Record current -> proposed version, affected public contract, compatibility evidence, and any migration/deprecation note in the existing plan or release record. Tests passing alone do not establish compatibility.
- Check the proposed version against the history of the selected release line, including prereleases. Maintenance releases on an older line remain valid after a newer major release. Missing history access is a verification gap, not proof a version is unused.
- Never change the contents of an already released version, move its tag, or republish it under the same version; build metadata alone is not a new version.
- Preparing a version does not authorize committing, tagging, pushing, or deploying. After authorized publication, verify the version and revision of the actual artifact, not only the source manifest.
