# Contributing an App

1. Copy `_template/` to a folder named after the application, and set `name` in `config/template.yaml` to match.
2. List apt packages in `config/packages.txt`, put the files the VM needs under `src/` and list each source and destination under `build.files` in `config/template.yaml`, write the build in `scripts/`, and the per-VM setup in `src/var/lib/cloud/scripts/per-instance/001_onboot` (executable: `git add --chmod=+x`).
3. Declare every value the user may provide under `inputs`. Mark it `required: true`, or give it a default or a generated value in `001_onboot`.
4. Write the user guide in `docs/content/apps/<name>.md` of frappe/central, add it to the table in `overview.md` there, and set `documentation` in `config/template.yaml` to `https://docs.frappe.io/cloud/new/apps/<name>`. See [User guides](README.md#user-guides).
5. Test the build on a fresh Ubuntu VM: install `common/config/packages.txt` and your `config/packages.txt`, copy each `build.files` entry of `common` and then yours, run your scripts in name order, then write `/etc/one-click/inputs.env` by hand and run `001_onboot`.
6. Open a pull request with what the app installs, which versions, and how you tested it.

A pull request is reviewed for:

- No secret, key or VM-specific value created at build time.
- Downloads pinned to a version and verified with a checksum.
- No user input interpolated into a shell command or config without quoting.
- `001_onboot` waiting until the service answers, then ending in `mark_ready`.
- A user guide in frappe/central that matches what `001_onboot` sets up.
- A maintainer listed in `config/template.yaml` who will answer issues about the app.

Merging builds the image in Cargo. An app whose build fails twice in a row is hidden from Central until fixed.
