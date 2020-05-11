Loading a YAML file into an object using the yaml library. We are not using any custom class structure here but this can be done too. YAML.parse can map the YAML structure into a 
class structure too and hence return an object model.

```
const YAML = require('yaml');

export function loadModelFromFile(file: string): any {
	try {
		const f = vscode.workspace.fs.readFile(vscode.Uri.file(file));
		return YAML.parse(f);
	} catch (err) {
		console.log(err);
	}
	return undefined;
}
```
