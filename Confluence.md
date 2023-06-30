# Confluence Subcommands

The confluence command contains several subcommands.

```
PS C:\> .\AtlasReaper.exe confluence --help

                                                   .@@@@
                                               @@@@@
                                            @@@@@   @@@@@@@
                                          @@@@@   @@@@@@@@@@@
                                         @@@@@  @@@@@@@@@@@@@@@
                                        @@@@,  @@@@        *@@@@
                                          @@@@ @@@  @@  @@@ .@@@
   _  _   _         ___                       @@@@@@@     @@@@@@
  /_\| |_| |__ _ __| _ \___ __ _ _ __  ___ _ _   @@   @@@@@@@@
 / _ \  _| / _` (_-<   / -_) _` | '_ \/ -_) '_|  @@   @@@@@@@@
/_/ \_\__|_\__,_/__/_|_\___\__,_| .__/\___|_|    @@@@@@@@   &@
                                |_|             @@@@@@@@@@  @@&
                                                @@@@@@@@@@@@@@@@@
                                               @@@@@@@@@@@@@@@@. @@
                                                  @werdhaihai
AtlasReaper 1.0.0.0

  attach             Attach a file to a page

  download           Download Attachment

  embed              Embed a 1x1 pixel image to perform farming attacks

  link               Add link to page

  listattachments    List Attachments

  listpages          List pages

  listspaces         List spaces

  search             Search Confluence

  help               Display more information on a specific command.

  version            Display version information.
```

## Attach

**Help**

```
PS C:\> .\AtlasReaper.exe confluence attach --help

AtlasReaper 1.0.0.0

  -a, --attachment    Attachment Id to attach to page (if attachment is already created)

  --at                User id to @ on the page (get user id from the jira listusers command)

  --comment           (Default: untitled) Comment for uploaded file

  -f, --file          File to attach

  -n, --name          Name of file attachment. (Defaults to filename passed with -f/--file

  -p, --page          Required. Page to attach

  -t, --text          Text to add to page to provide context (e.g "I uploaded this file, please take a look")

  -u, --url           Required. Confluence URL

  -c, --cookie        cloud.session.token

  -o, --output        Save output to file

  --help              Display this help screen.

  --version           Display version information.
```

**Example**

```
```

## Embed

**Help**

```
PS C:\> .\AtlasReaper.exe confluence embed --help

AtlasReaper 1.0.0.0

  --at             User id to @ on the page (get user id from the jira listusers command)

  -l, --link       Required. Url to listener

  -m, --message    Messgage to add to the page (i.e. I need you to take a look at this)

  -p, --page       Required. Page to embed

  -u, --url        Required. Confluence URL

  -c, --cookie     cloud.session.token

  -o, --output     Save output to file

  --help           Display this help screen.

  --version        Display version information.
```

**Example**

```
```

## Link

**Help**

```
PS C:\> .\AtlasReaper.exe confluence link --help

AtlasReaper 1.0.0.0

  --at             User id to @ on the page (get user id from the jira listusers command)

  -l, --link       Required. Url to link to

  -m, --message    Messgage to add to the page (i.e. I need you to take a look at this)

  -p, --page       Required. Page to embed

  -t, --text       (Default: Here) Link text to display

  -u, --url        Required. Confluence URL

  -c, --cookie     cloud.session.token

  -o, --output     Save output to file

  --help           Display this help screen.

  --version        Display version information.
```

**Example**

```
```

## ListAttachments

**Help**

```
PS C:\> .\AtlasReaper.exe confluence listattachments --help

AtlasReaper 1.0.0.0

  -a, --all        (Default: false) Return all attachments for supplied space

  --all-spaces     (Default: false) Return attachments for all spaces. WARNING!! This can make a lot of requests!

  -i, --include    Comma-separated list of extensions to include (e.g. png,jpeg)

  -l, --limit      (Default: 200) Number or attachments to return

  -p, --page       Page to return attachments for

  -s, --space      Space to return attachments for

  -x, --exclude    Comma-separated list of extensions to exclude (e.g. png,jpeg)

  -u, --url        Required. Confluence URL

  -c, --cookie     cloud.session.token

  -o, --output     Save output to file

  --help           Display this help screen.

  --version        Display version information.
```

**Example**

```
```

## ListPages

**Help**

```
PS C:\> .\AtlasReaper.exe confluence listpages --help

AtlasReaper 1.0.0.0

  --all           (Default: false) Return all pages (Returns every Page if no Space is specified)

  -b, --body      (Default: false) Print body of pages

  -l, --limit     (Default: 250) Number of results to return

  -p, --page      Page to return

  -s, --space     Space to search

  --status        Page Status (current, archived, deleted, trashed) Defaults to all

  -u, --url       Required. Confluence URL

  -c, --cookie    cloud.session.token

  -o, --output    Save output to file

  --help          Display this help screen.

  --version       Display version information.
```

**Example**

```
```

## ListSpaces

**Help**

```
PS C:\> .\AtlasReaper.exe confluence listspaces --help

AtlasReaper 1.0.0.0

  --all           (Default: false) Returns all spaces

  -l, --limit     (Default: 100) Number of results to return

  -s, --space     Space to search

  -t, --type      Space type to return (global, personal, ...?)

  -u, --url       Required. Confluence URL

  -c, --cookie    cloud.session.token

  -o, --output    Save output to file

  --help          Display this help screen.

  --version       Display version information.
```

**Example**

```
```

## Search

**Help**

```
PS C:\> .\AtlasReaper.exe confluence search --help

AtlasReaper 1.0.0.0

  -a, --all       (Default: false) Return all matches

  -l, --limit     (Default: 250) Number of results to return

  -q, --query     Required. String or phrase to query

  -u, --url       Required. Confluence URL

  -c, --cookie    cloud.session.token

  -o, --output    Save output to file

  --help          Display this help screen.

  --version       Display version information.
```

**Example**

```
```
