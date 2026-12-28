# java-service-archetype

The facts that the skills of the [dbUnit Claude plugin](https://github.com/dbunit/dbunit-claude-plugin) need, besides those of the `CLAUDE.md`. The settings for their scripts are in `repository.json`.

* **Release tags.** `v<x.y.z>`, which `maven-release-plugin` creates.
* **Layout.** One Maven module with the packaging `maven-archetype`. There is no Java code: the script `src/main/resources/META-INF/archetype-post-generate.groovy` generates every module of a project. Each folder of `src/test/resources/projects` is one test, and the site pages are in `src/site/asciidoc`.
* **Rules check.** Every rule applies, but those for Java and `changes.xml` find nothing to check. The generated Java code is text in the Groovy script, so read it by eye. Ignore a hit on a commit that `maven-release-plugin` made, such as `[maven-release-plugin] prepare release v1.2.0`.
* **Credit check.** It does not apply, as it reads the `changes.xml`.
* **Snapshot for probes.** `snapshot.sh` and `run_probe.py` need Java code. Use a plain copy, `git archive <sha> | tar -x -C <dir>`. A probe is a folder like those of `src/test/resources/projects`, run as "Checks while working" says.
* **Compiling one commit.** The `commitCheck` setting builds the archetype without its tests. It does not run the Groovy script, so an error there shows only in the tip checks.
* **Tip checks.** `verify_copy.sh . <work dir> <name>` runs that of the `tipChecks` setting, `clean verify`. It generates each test project, builds it with its own tests, and then runs its `verify.groovy`. It needs no Docker, and about ten minutes.
* **Database checks.** None.
* **Sweeps.** The written rules, probes, stale names with `git grep`, and the flat diff lists. The others need Java code.
* **Checks while working.** To run one test, copy its folder to an empty folder, and name that: `./mvnw verify "-Darchetype.test.projectsDirectory=<that folder>"`. The property `invoker.test` has no effect, because `maven-archetype-plugin` does not read it. The generated project is then in the `project` folder of that copy.
* **Site.** Build it in a throwaway copy with `./mvnw clean package site -Darchetype.test.skip=true`, and read the changed pages under `target/site`.
* **CI.** `build-any-branch.yml` has one job, `build`, which runs `clean verify` on Linux. It cannot start by hand. A pull request has a run of its own, also for a branch of the repository, and only that run builds the merge with the base branch. A push that changes only the site, `*.adoc` files, or `*.md` files starts no build. Reproduce with `./mvnw clean verify`. Of `known-causes.md`, only the first part applies. `publish-docs.yml` publishes the site, from `main` only.
* **Releases.** Every release so far shipped from `main`, and there is no release branch. `issue_status.py` expects the next minor release for work on `main`: when the maintainer plans a patch release from `main`, that patch is the right milestone, and the difference is no mistake. `releasing.adoc` has the steps.
* **Issues.** The labels are the default ones of GitHub. There are no areas and no project board. There is no milestone yet, so `create_issue.py` stops: ask the maintainer whether to create one.
