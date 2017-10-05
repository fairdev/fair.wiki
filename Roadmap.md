# Basic requirements
- Highly opinionated
   - Uses symlinks/files in a central place for configuration of applications, just like Pow.
- Runs as system service
   - Supports MacOS and potentially other platforms.
      - This means setting up DNS and firewall rules.
   - Runs as a specific user, not root.
- Can be run standalone.
- Provides a DNS resolver for the configured TLD, (".dev" by default).
- For folders that are symlinked
   - Looks for Rack app and runs it.
   - Looks for `public` folder and serves it as static content.
- Automatic xip.io support, strips off the majority of the domain name to get the application name.
- Automatic ngrok support, strips off the majority of the domain name to get the application name.
- HTTPS certificate support for the ".dev" TLD. (Generated locally and installed by the user.) This is necessary because of [Chrome's upcoming change](https://ma.ttias.be/chrome-force-dev-domains-https-via-preloaded-hsts/).
- Compatible with Pow
   - Forward- and backward-compatible. One can try this tool and go back to Pow without losing new applications they create or other configuration changes they make while using Fair.
   - If ~/.pow exists, it will be used. If changes are made using Fair, ~/.pow will be updated.
   - If ~/.powenv exists, it will be used.
   - If in Pow-compatible mode, user should be warned. Maybe there should be a comment in place of the normal config files?
- Restarts an app when `tmp/restart.txt` is touched in an application folder.
- Can proxy to port numbers. If a configured application is a file instead of symlink, it contains the port number that will be proxied.
- Friendly output when application fails to start.
- WebSocket support.
- CLI to make configuration changes and check application status.

# Comparison to existing projects

How is Fair an improvement over...

## [Pow](https://github.com/basecamp/pow)
- Pow lacks WebSocket support.
- Pow has [issue with Nack stepping on exception causes](https://github.com/basecamp/pow/issues/339).
- Pow does not have a CLI, though there are other projects that do this like [powder](https://github.com/powder-rb/powder).
- Pow development ceased in 2014, and updates are not being merged.

## [Invoker](https://github.com/code-mancers/invoker)
- Invoker does not run as a system service, or at least does not provide support for it.
- Invoker requires you to create an INI file for configuration.
- Invoker cannot proxy to port numbers to support non-Rack apps, though there is [a PR for it](https://github.com/code-mancers/invoker/pull/163).

## [puma-dev](https://github.com/puma/puma-dev)
- puma-dev does not have a command-line tool to manage symlinks, though powder can do some of it.
- puma-dev has no friendly errors when an application fails to start or the application name isn't configured.
- puma-dev is written in Go and is a pain for Ruby developers to contribute to.

# Future features:
- Support running non-rack apps.
- Process control for non-web processes (this is already supported by Invoker)
- Web UI:
   - Enumerate all configured apps, see which ones are running.
   - Change/add/remove apps
   - View/change other configuration like environment variables, timeouts
   - Control tunneling, like ngrok integration.
   - This is a feature that no other tool has. (Though Pow can have it using [Anvil](https://anvilformac.com), that's closed-source.)
