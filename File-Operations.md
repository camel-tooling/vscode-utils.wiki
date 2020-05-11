**Deleting a file:**

This example deletes a file in VS Code via internal fs api. 
`vscode.Uri.file` is used to generate a file uri from the given string path. 
This is required because the path could contain whitespaces or other special chars.

```
const file: string = `my/file/path/to/delete.txt`;
await vscode.workspace.fs.delete(vscode.Uri.file(file));
```
