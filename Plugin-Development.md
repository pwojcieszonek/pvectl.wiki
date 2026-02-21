# Plugin Development

pvectl has a plugin system that lets you add custom commands and resource types without modifying the core codebase. Plugins integrate seamlessly with the CLI and follow the same patterns as built-in commands.

## Plugin Types

pvectl supports two plugin types:

| Type | Location | Discovery |
|------|----------|-----------|
| **Gem-based** | Any installed gem named `pvectl-plugin-*` | Auto-discovered via `Gem.find_files` |
| **Directory-based** | `~/.pvectl/plugins/*.rb` | Loaded from local filesystem |

Both types use the same registration mechanism: `Pvectl::PluginLoader.register_plugin(YourClass)`.

## Gem-Based Plugins

Gem-based plugins are distributed as Ruby gems and auto-discovered at startup. This is the recommended approach for sharing plugins with others.

Your gem **must** be named `pvectl-plugin-<name>` (e.g., `pvectl-plugin-firewall`) and provide a file at `lib/pvectl_plugin/register.rb`. pvectl discovers this file via `Gem.find_files("pvectl_plugin/register")` and requires it at startup.

### Example Gem Structure

```
pvectl-plugin-firewall/
  lib/
    pvectl_plugin/
      register.rb          # Entry point (required)
    pvectl_plugin_firewall/
      command.rb            # Command implementation
  pvectl-plugin-firewall.gemspec
```

### Example Files

```ruby
# lib/pvectl_plugin/register.rb
require_relative "../pvectl_plugin_firewall/command"
Pvectl::PluginLoader.register_plugin(PvectlPluginFirewall::Command)
```

```ruby
# lib/pvectl_plugin_firewall/command.rb
module PvectlPluginFirewall
  class Command
    def self.register(cli)
      cli.desc "Manage Proxmox firewall rules"
      cli.command :firewall do |c|
        c.action do |_global, _options, args|
          puts "Listing firewall rules..."
        end
      end
    end
  end
end
```

## Directory-Based Plugins

Directory-based plugins are single `.rb` files placed in `~/.pvectl/plugins/`. Ideal for personal scripts and environment-specific commands.

### Example

```ruby
# ~/.pvectl/plugins/cluster_health.rb
class ClusterHealth
  def self.register(cli)
    cli.desc "Show cluster health summary"
    cli.command :health do |c|
      c.action do |global, _options, _args|
        puts "Checking cluster health..."
        # Your implementation here
      end
    end
  end
end

Pvectl::PluginLoader.register_plugin(ClusterHealth)
```

After saving this file, the `health` command is immediately available:

```bash
$ pvectl health
Checking cluster health...
```

## Registering Resource Types

Plugins can extend existing read-only commands by registering new resource types in their `ResourceRegistry`. Each command has its own: `Get::ResourceRegistry`, `Top::ResourceRegistry`, `Logs::ResourceRegistry`.

Handlers must implement `#list(node: nil, name: nil, **options)` (returns model objects) and `#presenter` (returns a presenter for formatting).

### Example: Adding a Resource to `get`

```ruby
# ~/.pvectl/plugins/get_pools.rb
class PoolsHandler
  include Pvectl::Commands::Get::ResourceHandler
  def list(node: nil, name: nil, **_options) = [] # return model objects
  def presenter = nil # return a presenter for formatting
end

class PoolsCommand
  def self.register(_cli)
    Pvectl::Commands::Get::ResourceRegistry.register(
      "pools", PoolsHandler, aliases: ["pool"]
    )
  end
end

Pvectl::PluginLoader.register_plugin(PoolsCommand)
```

After loading, `pvectl get pools` and `pvectl get pool` (alias) both work.

## Loading Order

Plugins are loaded in a specific order that matters for registry extensions:

1. **Built-in commands** -- all core commands and their registries are initialized first
2. **Gem-based plugins** -- discovered via `Gem.find_files("pvectl_plugin/register")`
3. **Directory-based plugins** -- loaded from `~/.pvectl/plugins/*.rb` (sorted alphabetically)

This order guarantees that ResourceRegistries exist before plugins attempt to register handlers in them.

## Error Handling

pvectl isolates plugin failures so a broken plugin never crashes the entire CLI:

- If a plugin **file fails to load** (syntax error, missing dependency), pvectl prints a warning to stderr and continues.
- If a plugin **fails during registration** (error in `.register`), pvectl prints a warning and continues.
- In both cases, all other plugins and built-in commands remain fully functional.

Example: `Warning: Failed to load plugin /home/user/.pvectl/plugins/broken.rb: undefined method 'foo'`

## Debugging

Enable debug mode for full stack traces on plugin errors (otherwise only a one-line warning is shown):

```bash
GLI_DEBUG=true pvectl health
```

## Tips

- **Follow existing patterns.** Look at built-in commands in `lib/pvectl/commands/` for reference.
- **Keep plugins focused.** One plugin = one command or resource type.
- **Use the `.register(cli)` contract.** The `cli` parameter is a GLI::App instance with full access to flags, switches, subcommands, and argument validation.
- **Test locally first.** Use `~/.pvectl/plugins/` during development, then package as a gem for distribution.
