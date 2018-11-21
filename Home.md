# Suggested Commands

```
humio cluster users list
humio cluster users add thomas@humio.com --name="Thomas Anagrius" 
humio cluster users update thomas@humio.com --root=true

humio repo list
humio repo rename <old> <new>
humio repo show <name>
humio repo rm <name>
humio repo create <name> [--retention-size=<gb>] [--retention-days=<num>] [--archiving-enabled=<bool>] [--archiving-bucket=<bucket>] [--archiving-region=<region>]
humio repo create --file=<path>
humio repo update <name> // same arguments as create
humio repo update --file=<path> ([-c] | [--create])

humio repo parsers list <repo>
humio repo parsers push <repo> (<file> | <url> | <github-path>) [--name=<name>] ([-u] | [--update])
humio repo parsers pull <repo> (<url> | <github-path>) <output-path> [--name=<name>]
humio repo parsers rm <repo> <name>

humio repo users add <repo> <username> [--admin-users=<bool>] [--allow-deletion=<bool>]
humio repo users rm <repo> <username>
humio repo users update <repo> <username> ([-c] | [--create]) // same arguments as add
  
humio cluster query-blacklist list
humio cluster query-blacklist add <pattern> [--repo=<name>] [--type=exact|regex]
humio cluster query-blacklist rm <blacklist-id>

humio cluster block-ingest <repo-name> --enabled=<bool>

humio cluster status [node]
  
humio view list
humio view rename <old> <new>
humio view show <name>
humio view rm <name>
humio view update --file=<path> ([-c] | [--create])
  
humio repo parsers
```