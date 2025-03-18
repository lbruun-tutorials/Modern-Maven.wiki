
If you are a Maven user you probably know about the `settings.xml` file. The `<servers>` section in that
file is the traditional way to supply credentials to Maven for how it should access a remote service.

The file is primarily personal and it typically doesn't make sense to have it in the VCS. There are exceptions, though,
for example definitions of repository mirrors which can _only_ be done via this file.


In a CI workflow you should always favor supplying credentials as environment variables instead of writing them 
to disk. Unfortunately, sometimes a `settings.xml` file is still required, but if so, it should look like this:

```xml
<settings>
    <servers>
        <server>
            <id>company-mvn-repo</id>
            <username>${env.COMPANY_MAVEN_REPO_USERNAME}</username>
            <password>${env.COMPANY_MAVEN_REPO_PASSWORD}</password>
        </server>
    </servers>
</settings>
```

As you can see the `settings.xml` simply become a vessel for credentials. In such case, it is sad that 
Maven forces us to have the file at all.


### GitHub's `setup-java` Action

Luckily, GitHub's own [setup-java action](https://github.com/actions/setup-java) can create such a dummy settings.xml file 
for us. For example, generating the above `settings.xml` file (as well as specifying which JDK the pipeline should use)
can be done like this:

```yaml
      - name: Set up Java and Maven settings
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'
          server-id: company-mvn-repo # Value of <id> in <server> section of generated settings.xml
          server-username: 'COMPANY_MAVEN_REPO_USERNAME'  # env variable name for username in <server> section of generated settings.xml
          server-password: 'COMPANY_MAVEN_REPO_PASSWORD'  # env variable name for password in <server> section of generated settings.xml
```


TIP: Note, that this GitHub Action also has features for
dealing with GnuPG secrets but such feature is no longer relevant now that we are using Bouncy Castle instead.
