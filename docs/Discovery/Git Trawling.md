# Git Trawling

## - [Juicy, Juicy Git Secrets - ![Homer Donuts Drool](Homer.jpg)](#GitTrawling-Juicy,JuicyGitSecrets-![HomerDonutsDrool](Homer.jpg)) - [Identify strings uniquely associated with the target.](#GitTrawling-Identifystringsuniquelyassociatedwiththetarget.) - [Candidate Strings (Hopefully others can add their sweet tricks here too):](#GitTrawling-CandidateStrings(Hopefullyotherscanaddtheirsweettricksheretoo):) - [GitGot](#GitTrawling-GitGot) - [Getting Started](#GitTrawling-GettingStarted) - [Querying](#GitTrawling-Querying) - [TruffleHog](#GitTrawling-TruffleHog) - [GitTools](#GitTrawling-GitTools) - [Operational Security Considerations](#GitTrawling-OperationalSecurityConsiderations) Juicy, Juicy Git Secrets - ![Homer Donuts Drool](Homer.jpg)

### Identify strings uniquely associated with the target.

Before using this technique, it is recommended that you build a list of strings to use while querying. The best results are found with this technique after identifying strings that are uniquely associated with the target organisation and are unlikely to referenced publicly. An example of a good string for the list would be the internal domain name of the target organisation. An example of a bad candidate string, would be the public domain of the organisation (If it is also the internal domain, you'll just have to wade through the pool of results).

While performing initial iterations of this technique note any strings you can use in further recursions while reviewing identified Git repositories. You should manually review (time permitting) at least at a high-level, any repository that has strong association with the target organisation regardless of whether it contains secrets/credentials.

Keep in mind some languages name libraries in a "backwards" format (If you know the proper wording to describe this please update :cheeky:) so it is worth searching the internal and public domains reversed. For example, internal libraries for the *some.organisation.local* could be prefixed as *local.organisation.some.[library]*.

**Discovery Loop:**

1. Collate list of strings unique to target organisation
2. Query repositories with GitGot
3. Search repositories/users identified with TruffleHog
4. High level manual review of identified repositories noting any new strings to add to the list
5. Consider Googling new candidate strings as well

#### Candidate Strings (Hopefully others can add their sweet tricks here too):

- Internal domain names
- Reversed internal domain names
- Public domain names (High amount of false positives or not useful results)
  - Do WHOIS analysis for alts; e.g `cybercx.com`  may lead you to `ccxsta.com`
- Reversed public domain names
- Domains and tenancy GUIDs registered to the client's M365 tenancy: [`Get-AADIntTenantDomains`](https://o365blog.com/aadinternals/#get-aadinttenantdomains) `-Domain example.com`
- Internal SMB file share names if leaked in PDF footers

### GitGot

Once you have identified some strings to get yourself started, you can perform your initial searches. The first tool you need is GitGot by BishopFox which can be found here: <https://github.com/BishopFox/GitGot>

GitGot is a simple to use, but effective tool for identifying content associated with a target organisation.

#### Getting Started

Installation instructions for GitGot are detailed in the [readme.md](http://readme.md) for the repository. After installing the required prerequisites and GitGot, you need to hard code a Git API access token into the main script file for the tool. This access token does not require any permissions or scope.

To generate an access token:

1. Logon to GitHub or create an account if you do not already have one.
2. Navigate to the settings for your GitHub account.
3. Navigate to the "Developer Settings" page.
4. Navigate to Personal Access Tokens.
5. Generate a new token (This will require you to re-authenticate).
6. Assign your token an appropriate "note", make sure all the permissions/scopes are unchecked and hit generate.

Set the *ACCESS\_TOKEN* variable in the gitgot.py script and you are ready to roll.

#### Querying

You can run a GitGot query with the following command line:

```
./gitgot.py -q [query]
```

Once you've run a query, GitGot will drop you into a terminal UI for manually reviewing the results. The UI will display the relevant commands and their corresponding keys. The import keys to note are:

- a - add to log - Adds the content to the log
- r - ignore repo - Skips all future results found in the current repository
- u - ignore user - Skips all future results found in repositories of the current user
- f - ignore filename - Skips all future results found in files with the same name

As is discussed above, if you find information suggesting a repository or user is associated with the target organisation, you should review (at least a high level) it even if there aren't secrets/credentials. You want to be looking for strings you can use in further queries.

### TruffleHog

Trufflehog is a tool for searching Git repositories for secrets and credentials. At the time of writing, the [readme.md](http://readme.md) state the tool has support for finding 700 types of credentials/secrets.

To install Trufflehog follow the instructions in the [readme.md](http://readme.md) file within Trufflehogs GitHub repository: <https://github.com/trufflesecurity/trufflehog>

Once you've identified a user that has at least a single repository with content associated with the target organisation, let the hog out of the pen with the following command:

```
trufflehog github --org=[user]  
  
Profit!
```

### GitTools

GitTools is a collection of scripts from [InternetWache.org](/display/STA/Git+Trawling) that can be found here <https://github.com/internetwache/GitTools>.

The tools finder.py and dumper.sh can be used in conjunction to firstly find webservers that are exposing a useful .git directory, by confirming if the .git/HEAD contains a refs/heads. The finder script can be fed a large list of hosts to allow for coverage over a large environment.

Once discovered the dumper.sh can be utilised to extract as much information as possible.

The final script, extractor.sh can be used to extract and restore commits from a discovered git repository. This can be useful for finding accidentally committed credentials etc.

### Operational Security Considerations

1. Mature clients may leave honeypot creds in public git repos and monitor the attempted usage of those creds. This may lead to the exercise being detected prematurely. This is an unlikely scenario but one that may be worth considering depending your clients context and maturity level.
2. Some of these tools require you to use a GitHub API key. It is best to use an account not associated with your work/personal repo to generate an API key to avoid your account being banned if abuse is suspected.