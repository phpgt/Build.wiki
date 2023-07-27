The outer keys of the `build.json` define the file-matching patterns that will trigger the individual tasks. For one off builds, each pattern that has matching files will execute in turn. For builds that are _watching_, a file watcher will trigger whenever a file changes that is matched by the pattern.

For example, to trigger a build whenever a Jpeg image changes in the `images` directory, a match pattern of `images/*.jpg` can be used. Extended wildcard patterns can be used, which can recursively match file paths. For example, a build can be triggered whenever any ES6 source file is changed within the `script` directory, by using `script/**/*.es6`.

With the two patterns explained above, an empty `build.json` would look like this:

```json
{
	"images/*.jpg": {
	},

	"script/**/*.es6": {
	}
}
```
