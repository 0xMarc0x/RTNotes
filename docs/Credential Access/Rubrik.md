# Rubrik

## What is Rubrik?

Rubrik is a cloud data management and data security company that advertises a "zero trust" ransomware backup/recovery solution. It looks like this:

![](82d5cd584145c67da5100ef4d051d19e9d7a392788f4ff8ce7865f6ec6b22fb0)

## Attack Surface

Rubrik has a web interface and API that can you can interact with via the "playground" feature on the web app or via the PowerShell module. This post will discuss interacting with the playground API's in the web interface because I figured it would be harder to log/monitor. The web interface has Active Directory integration so if you compromise an account with access it's likely you can perform all these steps from within there.

## Attacking the API

You can find the API's at the following locations in the web interface:

- **https://<host>/docs/v1/playground**
- **https://<host>/docs/v2/playground**
- **https://<host>/docs/v3/playground**
- **https://<host>/docs/internal/playground**

If you happen to 'acquire' a key to the API you can punch it in the 'Authorize' feature which just adds a basic auth header or bearer token to the HTTP requests. All responses can be downloaded from the web interface to parse locally.

![](b1ba660d0791a547fb982618768e013ebc7cd238de970b2ba6c2ce4ccda029b7)

### List Hosts

Within the API you can list every host that's enrolled by hitting **/api/v1/host**

![](07be07d092711bc0629eed3eb96c5748f0df069c28550fbfd7f91342cc65d760)

### List Filesets

Filesets are an abstraction of filesystems of the endpoints enrolled within the service. Snapshots are taken of filesets at regular intervals to backup the local files on the machine. They can be configured to exclude certain file extensions. Filesets can be listed by hitting **/api/v1/fileset**

**![](5b2e2c2364745d141ffd37fc89965f6e598f53cfc1c7346ff0659c4fb3062f3e)**

### List All Snapshots for a Fileset

You can list all the snapshots for a fileset by using the 'id' parameter from the previous request with the **/api/v1/fileset/<fileset\_id>** endpoint.

![](66a4127d0fed23fa6d76baf917e4f35db32b6dc9d545ea305f36bbc187be26c2)

### Listing Files Within a Snapshot

Selecting the most recent snapshot using the 'id' parameter in the previous request it's possible to list files by requesting **/api/v1/fileset/snapshot/<snapshot\_id>/browse?path=<any\_file\_path>**. The following screenshot shows listing the C:\Users directory.

![](5ffb36134eb3942d83aaadb26a92a10fd8932d6d78e0cd2f1864a78dbb5140eb)

### Targeting Credentials

Say for instance you happen to identify a domain controller that's been enrolled into the service and has snapshot listings available you can then confirm the presence of sensitive files (e.g. C:\Windows\NTDS....)

![](179327b09f145c1b4623cff26186b94bb69cf8b73a985e9eff77be9ef367ae07)

### Extracting Credentials

There are a few different ways to extract files from snapshots within Rubrik. Reading through the documentation the best option appeared to be creating an asynchronous job within the **internal** APIs (because it doesn't email the user account being used for cred dumping from a snapshot). Targeting the endpoint **/api/internal/fileset/snapshot/<snapshot\_id>/download\_files** with the following POST body kicks off the job:

```
{
	"sourceDirs": [
		"<target_dirs>"
	],
	"legalHoldDownloadConfig": {
		"isLegalHoldDownload": false
	}
}
```

Note: I did some reading and the **isLegalHoldDownload** parameter appears to be to retain files for legal reasons. I set this parameter to false in the hopes this dump would be ephemeral.

The following screenshot shows an async job being created for the ntds.dit file identified in the previous step.

![](35ae41bc67e0a0cdaa071807dabc999cc4db40a2d5b2fedf7a542801b73d8be9)

### Retrieving Credentials

The above request responds with (yet another) 'id' parameter for the scheduled job. The status of this job can then be confirmed with the **/api/v1/fileset/request/<DOWNLOAD\_SNAPPABLE\_FILE\_ID>**endpoint.

![](182e9a77dd9ac35fc0cef49e539e2da15fefbc9382deab9b88da393c960ef133)

The response here indicates the job was successful as well as providing a very useful href link. This link can then be used in the url to browse to **https://<host>/download\_dir/<DOWNLOAD\_SNAPPABLE\_FILE\_ID>/<requested\_file>**and the download will commence.

![](133b1de7c76a1d3292adba41cfcdb34df340dc1a632094f4fb696d62aa8db1f0)

Obviously to extract credentials locally you'll need the SYSTEM hive which can be dumped using the same steps above. You should actually be able to request both in the same POST request according to the documentation.

Then you can just use secretsdump.py to extract all the creds :laugh:

![](abcbcec235dc36427ce94d9ffd854b5b8e62617c3d8b1831858f8dfbf077eba5)

## Future Work

Rubrik appears to be pretty complex and has a lot of functionality to explore. There seems to also be a lot of features that tie in with an organisations AWS tenancy which could also yield interesting results.