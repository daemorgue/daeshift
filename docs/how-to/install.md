# Install daeshift

1. Install the programs listed in
   [`requirements/prerequisites`](../../requirements/prerequisites)
   with your system's package manager, so they're on `PATH` in your
   own shell. A copy bundled with another tool doesn't count, such as
   pi's own `node`: daeshift's git hooks and the `backlog` and `groma`
   commands also run outside pi. daeshift checks these programs but
   never installs them.

2. Clone daeshift to `~/.daeshift` and run its installer:

   ```
   git clone https://github.com/daemorgue/daeshift.git ~/.daeshift
   ~/.daeshift/bin/daeshift --install
   ```

   The installer checks the clone and the prerequisites, lists every
   change it will make, and asks first. On a fresh clone it checks out
   the newest release. It creates `~/.daeshift/local/`, which git
   ignores, and installs the pinned tools there. It also turns on
   daeshift's git hooks for every repo under
   `~/.daeshift/local/projects/`, with one setting in your global git
   config. Running it again changes nothing.

3. Add the `PATH` line the installer prints to your shell profile. If
   git has no name and email yet, set them as the installer says.

4. Add a project. daeshift clones its project repo into
   `local/projects/`, then each code repo the project lists into its
   `repositories/` folder, and sets each clone up: git ignores the
   files agent tools write there, and a `groma` link points to the
   repo's map. `--name` sets the project's name. Without it, the name
   comes from the URL:

   ```
   daeshift --add-project git@github.com:you/project-context.git --name project
   ```

5. Start a session in it:

   ```
   daeshift --list-projects
   daeshift --project project
   ```

   `daeshift --project` starts the agent tool named by `runner:` in
   `~/.daeshift/local/config.yaml` (only `pi` so far), in the
   project's folder, with daeshift's instructions, skills, and prompts.

You can set `DAESHIFT_HOME` to keep `local/` somewhere other than
`~/.daeshift`, but daeshift's git hooks then don't run, because they
only look in `~/.daeshift/local/projects/`.
