Opening a file in VS Code uses a Document, which you have to create (or `open` in the VS Code API) and then hand to another API to actually open it in an editor window.

```
  const newFileFullPath: string = `my/file/path/to/open.txt`;
  await kamelExe.invoke(`init "${newFileFullPath}"`);
  const textDocument = await vscode.workspace.openTextDocument(newFileFullPath);
  await vscode.window.showTextDocument(textDocument);
```