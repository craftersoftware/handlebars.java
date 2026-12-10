# Publishing Crafter's Handlebars fork

Publish to `https://maven.pkg.github.com/craftersoftware/handlebars.java`.
Maven Central remains the source for third-party dependencies. The Maven
coordinates and versions are unchanged, including the `org.craftercms:handlebars.java`
parent POM. Existing Central releases remain available.

Run the **Publish Maven packages** workflow manually on the reviewed release
branch or tag in `craftersoftware/handlebars.java`. It uses the repository's
`GITHUB_TOKEN` with `packages:write`; it does not need Sonatype credentials or
a signing key. Forks cannot run the publishing job. Choose a new version for
future releases; do not overwrite an already published version.

For a local release, configure this server in `~/.m2/settings.xml`:

```xml
<settings>
  <servers>
    <server>
      <id>github</id>
      <username>${env.GITHUB_ACTOR}</username>
      <password>${env.GITHUB_TOKEN}</password>
    </server>
  </servers>
</settings>
```

Use your GitHub username and a classic personal access token with
`write:packages` and access to the publishing repository. Keep the token out
of source control. From the repository root, run:

```sh
mvn --batch-mode --no-transfer-progress -pl '!tests,!handlebars-maven-plugin-tests' clean deploy -Pgithub-packages
```

This publishes all library modules, the Maven plugin, sources, Javadocs and
the parent POM. The two test applications are not published.
Before merging the CMS consumer changes for ticket #1547, publish the versions
referenced by both CMS version lines and verify a clean-cache build using a
classic token with `read:packages`. GitHub requires authentication even for
public Maven packages.
