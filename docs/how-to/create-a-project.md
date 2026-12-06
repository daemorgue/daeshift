# Create a project

1. Make the project repo. `--new-project` creates it in
   `~/.daeshift/local/projects/`, with an empty board, the Definition
   of Done, a wiki start page, the next-task command, and the git hook
   settings. It commits once and doesn't touch the network:

   ```
   daeshift --new-project demo
   ```

2. To share it, create an empty repository on your Git host, then add
   it as the remote and push, as the command prints:

   ```
   git -C ~/.daeshift/local/projects/demo remote add origin git@github.com:you/demo.git
   git -C ~/.daeshift/local/projects/demo push -u origin main
   ```

3. Record the remote's default branch. Without it, `--pull` fails on
   the project with "has no default branch for origin":

   ```
   git -C ~/.daeshift/local/projects/demo remote set-head origin --auto
   ```

4. To add code repos, list each in the project's `.config/repos.yaml`
   and in `projects` in `backlog/config.yml`, commit and push, then
   clone them:

   ```
   daeshift --project demo --pull
   ```

`--pull` only fast-forwards: a repo with changes or on another branch
is skipped and left as it is.
