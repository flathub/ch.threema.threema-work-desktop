# Threema for desktop (beta) on Flathub

This repository contains the Flatpak manifest for the beta version of Threema 2.0 Work for desktop, `ch.threema.threema-work-desktop`. This is the official package, maintained by Threema.

**To install the app, go to its [Flathub page](https://flathub.org/apps/ch.threema.threema-work-desktop).**

> [!IMPORTANT]
> **Did you install Threema from `releases.threema.ch`?** That Flatpak remote has been retired and no longer provides updates. Please [switch to Flathub](#switch-from-the-old-threema-remote) to keep receiving them.

## Switch from the old Threema remote

We used to distribute this app through our own Flatpak remote, `threema-desktop`. It has been replaced by Flathub, and its signing key has expired and won't be renewed.

You are affected if this command shows `threema-desktop` next to the app instead of `flathub`:

```sh
flatpak list --app --columns=application,origin | grep ch.threema.threema-work-desktop
```

Updating or installing from the old remote may also fail with a message about an expired key, or with this error:

```
No such ref 'app/ch.threema.threema-work-desktop/x86_64/master' in remote threema-desktop
```

To switch, quit Threema and follow these steps:

1. Make sure Flathub is set up:

   ```sh
   flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
   ```

2. Uninstall the old version. **Don't add `--delete-data`**, and don't choose to delete app data if you use a software manager. Otherwise, your local Threema data is deleted.

   ```sh
   flatpak uninstall ch.threema.threema-work-desktop
   ```

3. Remove the old remote:

   ```sh
   flatpak remote-delete threema-desktop
   ```

   If this reports that the remote wasn't found, it's already gone and you can continue.

4. Install the app from Flathub:

   ```sh
   flatpak install flathub ch.threema.threema-work-desktop
   ```

The app ID is the same as before, so the new installation uses your existing app data. To check that the switch worked, run the `flatpak list` command above again. It should now show `flathub`.

## Get help

- **Problems with the Flatpak package** (installing, updating, permissions): [open an issue](https://github.com/flathub/ch.threema.threema-desktop/issues) in this repository.
- **Problems with the app itself, and feature requests**: contact [Threema Support](https://threema.ch/support).
- **Security issues**: follow the [security policy](https://github.com/threema-ch/threema-desktop/blob/HEAD/SECURITY.md).

The source code of the app is available at [threema-ch/threema-desktop](https://github.com/threema-ch/threema-desktop).
