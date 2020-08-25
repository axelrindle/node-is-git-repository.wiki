## `function isGitRepository(cwd: string | null) => Promise<Error | null>`

Asynchronously tests whether the given directory is a valid git repository.

### Parameters

| Name | Description | Default value? |
| ---- | ---- | ---- |
| `cwd` | The directory to check. | `process.cwd()` (current working directory) |

### Return Value

Returns a Promise that resolves with `null` if the given directory is a valid git repository, with an `Error` otherwise.

## `function isGitRepository(cwd: string | null) => Error | null`

Synchronous version.


### Parameters

| Name | Description | Default value? |
| ---- | ---- | ---- |
| `cwd` | The directory to check. | `process.cwd()` (current working directory) |

### Return Value

Returns `null` if the given directory is a valid git repository, with an `Error` otherwise.