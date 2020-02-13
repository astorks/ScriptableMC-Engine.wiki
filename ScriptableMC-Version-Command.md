# `/scriptablemc version`

### Aliases
- `/smc version`
- `/smc v`
- `/smcv`

### Description
Checks the github release api for any updates.<br />
This will make an HTTPS request to `https://api.github.com/repos/astorks/ScriptableMC-Engine/releases/latest`<br />
If `version_check: false` is set in the config.yml this command will do nothing.

### Example
##### If no update is found:
`/smc version`<br />
![](https://i.imgur.com/dyIAa0d.png)
##### If an update is available:
`/smc version`<br />
![](https://i.imgur.com/zzIqDFx.png)