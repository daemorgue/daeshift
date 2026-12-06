# Serve the board and maps

daeshift can run each project's board and each code repo's map as a
service you open in a browser: a systemd user service on Linux, a user
LaunchAgent on macOS.

1. Give each one a port of its own in `~/.daeshift/local/config.yaml`:

   ```yaml
   runner: pi
   projects:
     daemorgue:
       board: 4748
       repos:
         daeshift: 4747
   ```

2. Run the installer. It checks each project and repo, lists the
   services to set up, update, or remove, and asks first:

   ```
   daeshift --install
   ```

3. On Linux, to keep the services running after you log out, run the
   `sudo loginctl enable-linger` command it prints. daeshift never runs
   sudo itself. On macOS, the services start when you log in and stop
   when you log out.

A session started with `daeshift --project <name>` links its tasks to
that project's board address. A project with no board port gets task
IDs without links.
