[**Snapper Project**](../../../README.md) • **Docs**

***

[Snapper Project](../../../README.md) / [utils/fileUtils](../README.md) / deleteLockFiles

# Function: deleteLockFiles()

> **deleteLockFiles**(`mainDir`): `string`[]

Deletes all package manager lock files (yarn.lock, pnpm-lock.yaml, package-lock.json)
from the given directory.

This function checks for the existence of the various lock files in the given
directory and deletes them if found. It logs the deletion of each file using
the `logger` module.

## Parameters

• **mainDir**: `string`

The main directory where lock files will be deleted.

## Returns

`string`[]

- An array of the names of the deleted lock files.

## Defined in

[utils/fileUtils.ts:182](https://github.com/asifqatar/Snapper/blob/dc89588e72e773a4497331947ebb33c3b115be43/utils/fileUtils.ts#L182)
