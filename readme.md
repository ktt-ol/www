# Website of the Hackspace Oldenburg / Mainframe

## TODO

- Fix mini calendar (sometimes doesn't show any entries)

## Potential Improvements

- Bring back introduction block on main page -- something like on <https://jugendhackt.org/> perhaps?
- English translations?
- Write more about Do's & Don't in the space (at about/about.md)
- Write more about self-organised groups and how we make decisions
- Move space status to top on mobile

## Development

You'll need [Zola](https://www.getzola.org/) for generating the static site and
Python for generating the photo albums. You may install the tools locally or use
the provided `nix` devshell.

### Nix setup

To use the devshell on a system other than NixOS, install Nix as described on
<https://nixos.org/download/>:

```sh
sh <(curl --proto '=https' --tlsv1.2 -L https://nixos.org/nix/install) --daemon
```

Enable flakes by adding this line to `/etc/nix/nix.conf`:

```
experimental-features = nix-command flakes
```

Restart the daemon with `sudo systemctl restart nix-daemon`, open a new shell
and run `nix develop` in this directory.

With [direnv](https://direnv.net/), run `direnv allow` once instead, and the
devshell loads automatically when you enter the directory. Put personal
additions into `.envrc.local`, which is loaded as well and ignored by git.

### Starting Zola

Run `zola serve` to build the site and run a local server:

```sh
$ zola serve
Building site...
Checking all internal links with anchors.
> Successfully checked 1 internal link(s) with anchors.
-> Creating 114 pages (0 orphan) and 41 sections
Done in 789ms.

Listening for changes in /./{config.toml,content,sass,static,templates}
Press Ctrl+C to stop

Web server is available at http://127.0.0.1:1111 (bound to 127.0.0.1:1111)
```

The production site is built and deployed using GitHub Actions.

To generate the IFS pages and albums, run the following Python scripts:

```sh
python3 ifs.py
python3 albums.py
```
