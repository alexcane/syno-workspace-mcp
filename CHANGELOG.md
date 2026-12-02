# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.3.0] - Unreleased

### Breaking changes

- The tools only work inside Drive team folders (`/team-folders/...`). The DSM
  account's private space (`/mydrive`) is refused, and so is a file ID that
  points there. Folder parameters no longer default to `/mydrive`.

### Added

- Default team folder (`SYNO_DEFAULT_FOLDER`): folder parameters default to it,
  relative paths such as `reports/q1.pdf` are resolved against it, and the
  server instructions tell the assistant to work there. `/setup` saves the first
  team folder of option A; option B now asks for the team folder and checks that
  the account can open it.
- `spreadsheet_create` takes a `folder_path` (the default team folder if omitted)
  and returns the new file's `path`: the server moves the file out of `/mydrive`,
  where the Spreadsheet API always creates it.

### Fixed

- `drive_move_file` reported "file or folder not found" (code 1003) after a
  successful move to another team folder: Drive gives the moved item a new file
  ID. The server now looks the item up in the destination, and renames before
  moving.

### Upgrading

- Installations set up with `/setup` before 1.3.0 have no default team folder:
  add `SYNO_DEFAULT_FOLDER: "workspace"` (or your folder) to the environment of
  the `mcp` service, or run the setup again. Without it, the tools still work
  with absolute `/team-folders/...` paths and the assistant is asked to list the
  team folders first.
- Files in the account's `/mydrive` are no longer reachable through the tools:
  move them to a team folder in Synology Drive.

## [1.2.2] - 2026-11-16

- Restructured README around the Container Manager install; installation
  instructions for AI agents (`llms-install.md`).

## [1.2.1] - 2026-11-16

- `drive_list_files` on `/team-folders` lists the team folders the account can
  open.

## [1.2.0] - 2026-11-16

- `/setup` page: configures the server from the browser and prepares the DSM
  account.

[1.3.0]: https://github.com/alexcane/syno-workspace-mcp/compare/v1.2.2...HEAD
[1.2.2]: https://github.com/alexcane/syno-workspace-mcp/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/alexcane/syno-workspace-mcp/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/alexcane/syno-workspace-mcp/releases/tag/v1.2.0
