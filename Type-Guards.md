Type Guards can be used to ensure an object which could be of many types is actually of a specific type. In the below example the given object passed to the function can be either A or B. So if we want to check
if that obj is of type A we check for a variable only type A has.

```
export function isA(obj: A | B): obj is A {
	return obj && (obj as A).aSpecialVariableOnlyADoesHave !== undefined;
}
```
