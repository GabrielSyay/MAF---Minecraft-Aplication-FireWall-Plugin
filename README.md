# MAF - Minecraft Application Firewall

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Minecraft](https://img.shields.io/badge/minecraft-1.17--1.21-green)
![Java](https://img.shields.io/badge/java-8+-orange)

**MAF** is an advanced network firewall plugin for Minecraft servers that provides region-based connection control, VPN/Proxy detection, and intelligent world routing.

## Features

### 🌍 Region-Based Access Control
- Restrict connections based on player's country/region
- Support for whitelist and blacklist modes
- ISO 3166-1 alpha-2 country code support
- Automatic geolocation using IP-API

### 🛡️ VPN & Proxy Detection
- Detect and block VPN connections
- Identify proxy servers
- Tor network detection
- Datacenter/hosting IP detection

### 🗺️ World Routing System
- Automatically route players to specific worlds based on their country
- Configure which worlds players can access per region
- Prevent unauthorized world access
- Customizable spawn locations per country

### 📊 Statistics & Monitoring
- Track allowed and blocked connections
- Detailed breakdown by block reason
- Real-time connection monitoring

### 🔧 Advanced Features
- IP whitelist to bypass all checks
- Multi-language support (EN, PT-BR, ES, IT, RU, ZH)
- Highly configurable
- API caching to minimize requests
- Async processing for optimal performance

## Installation

1. Download the latest `MAF-1.0.0.jar` from releases
2. Place the JAR file in your server's `plugins` folder
3. Restart your server
4. Configure the plugin in `plugins/MAF/configs/config.yml`

## Configuration

### Main Configuration (`configs/config.yml`)

```yaml
# Language selection
language: en  # Available: en, pt_br, es, it, ru, zh

# Firewall settings
firewall:
  enabled: true
  allow-on-geo-failure: true

# VPN Detection
vpn-detection:
  enabled: false
  block-proxy: true
  block-tor: true
  block-hosting: false

# Region Restriction
region-restriction:
  enabled: false
  mode: disabled  # Options: disabled, whitelist, blacklist
  countries:
    - US
    - GB
    - CA

# World Routing
world-routing:
  enabled: false
  default-world: world
```

### World Routing (`configs/worlds-routing.yml`)

```yaml
# Define spawn worlds per country
spawn-routing:
  US: world_us
  BR: world_br
  EU: world_eu

# Define accessible worlds per country
world-access:
  US:
    - world
    - world_us
    - world_nether
  BR:
    - world
    - world_br
```

## Commands

| Command | Permission | Description |
|---------|-----------|-------------|
| `/maf help` | `maf.admin` | Show help menu |
| `/maf reload` | `maf.admin.reload` | Reload configuration |
| `/maf stats` | `maf.admin.stats` | View connection statistics |
| `/maf whitelist add <ip>` | `maf.admin.whitelist` | Add IP to whitelist |
| `/maf whitelist remove <ip>` | `maf.admin.whitelist` | Remove IP from whitelist |
| `/maf whitelist list` | `maf.admin.whitelist` | List whitelisted IPs |

## Permissions

| Permission | Default | Description |
|-----------|---------|-------------|
| `maf.admin.*` | op | Access to all admin commands |
| `maf.admin.reload` | op | Reload configuration |
| `maf.admin.stats` | op | View statistics |
| `maf.admin.whitelist` | op | Manage IP whitelist |
| `maf.admin.bypass` | op | Bypass all firewall checks |

## Examples

### Example 1: Only Allow European Players

```yaml
region-restriction:
  enabled: true
  mode: whitelist
  countries:
    - GB  # United Kingdom
    - FR  # France
    - DE  # Germany
    - IT  # Italy
    - ES  # Spain
```

### Example 2: Block Specific Countries

```yaml
region-restriction:
  enabled: true
  mode: blacklist
  countries:
    - CN  # China
    - RU  # Russia
```

### Example 3: Enable VPN Detection

```yaml
vpn-detection:
  enabled: true
  block-proxy: true
  block-tor: true
  block-hosting: false
```

### Example 4: Route US Players to Specific World

```yaml
# In config.yml
world-routing:
  enabled: true
  default-world: world

# In worlds-routing.yml
spawn-routing:
  US: world_america
  GB: world_europe
  BR: world_south_america
```

## Language Support

MAF includes built-in support for multiple languages:

- 🇺🇸 English (`en`)
- 🇧🇷 Portuguese Brazil (`pt_br`)
- 🇪🇸 Spanish (`es`)
- 🇮🇹 Italian (`it`)
- 🇷🇺 Russian (`ru`)
- 🇨🇳 Chinese (`zh`)

Change the language in `config.yml`:
```yaml
language: pt_br
```

## Country Codes Reference

Common ISO 3166-1 alpha-2 country codes:

| Code | Country | Code | Country |
|------|---------|------|---------|
| US | United States | BR | Brazil |
| GB | United Kingdom | MX | Mexico |
| CA | Canada | AR | Argentina |
| DE | Germany | AU | Australia |
| FR | France | JP | Japan |
| ES | Spain | CN | China |
| IT | Italy | KR | South Korea |
| RU | Russia | IN | India |

[Full list of country codes](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)

## API Information

MAF uses [IP-API](http://ip-api.com/) for geolocation services:
- **Free tier**: 45 requests/minute
- **Caching**: Results are cached for 30 minutes
- **No API key required**

## Performance

- Async geolocation lookups (non-blocking)
- Intelligent caching system
- Minimal server impact
- Optimized for high player counts

## Compatibility

- **Minecraft**: 1.17.x - 1.21.x
- **Server Software**: Spigot, Paper, Purpur
- **Java**: 8 or higher

## Building from Source

```bash
git clone https://github.com/yourusername/MAF.git
cd MAF
mvn clean package
```

The compiled JAR will be in `target/MAF-1.0.0.jar`

## Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Contact server administrators

## License

This project is licensed under the MIT License.

## Credits

Developed for enhanced server security and player management.

---

**Note**: Always test configuration changes in a development environment before applying to production servers.
