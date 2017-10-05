# Basic requirements
- Runs as system service
   - Supports MacOS and potentially other platforms.
      - This means setting up DNS and firewall rules.
   - Runs as a specific user, not root.
- Can be run standalone.
- Uses symlinks/files in a central place for configuration of applications, just like Pow.
- Compatible with Pow
   - Forward and backward compatibility. Someone can try this tool and go back to Pow without losing new applications they created or other configuration changes they made.
   - If ~/.pow exists, it will be used. If changes are made using Fair, ~/.pow will be updated.
   - If ~/.powenv exists, it will be used.
   - If in Pow-compatible mode, user should be warned. Maybe there should be a comment in place of the normal config files?
- Can run Rack apps.
- Restarts an app when `tmp/restart.txt` is touched.
- Can proxy to port numbers.
- Output when application fails to start.
- SocketIO support.
- CLI to make configuration changes and check health.

# Comparison to other projects

How is Fair an improvement over...

## [Pow](https://github.com/basecamp/pow)
- Pow is lacking SocketIO support.
- Pow has issues with Nack stepping on exception causes.
- Pow does not have a CLI, though there are other projects that do this like [powder](https://github.com/powder-rb/powder).
- Pow development has ceased, updates are not being merged.

## [Invoker](https://github.com/code-mancers/invoker)
- (SocketIO support? Not sure if Invoker supports.)
- Invoker does not runs as system service.
- Invoker requires you to create an INI file for configuration.
- Invoker cannot pick up configuration changes on the fly, you must restart it.
- Invoker cannot proxy to port numbers to support non-Rack apps, though there is a PR for it.
- Invoker development has ceased, updates are not being merged.

## [puma-dev](https://github.com/puma/puma-dev)
- puma-dev does not have a command-line tool to manage symlinks, though powder can do some of it.
- puma-dev has no friendly errors when an application fails to start or the application name isn't configured.
- puma-dev is written in Go and is a pain for Ruby developers to contribute to.

# Future features:
- Can run non-rack apps.
- Process control for non-web processes (this is already supported by Invoker)
- Web UI:
   - Enumerate all configured apps, see which ones are running.
   - Change/add/remove apps
   - View/change other configuration like environment variables, timeouts
   - Control tunneling, like ngrok integration.
   - This is a feature that no other tool has. (Though Pow can have it using [Anvil](https://anvilformac.com), that's closed-source.)
