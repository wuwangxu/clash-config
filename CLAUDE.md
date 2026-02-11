# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a [subconverter](https://github.com/tindy2013/subconverter) remote configuration project. The entire configuration lives in a single INI file (`clash_config.ini`), hosted remotely and referenced via subconverter's `config=` URL parameter to define proxy groups, rulesets, and traffic routing rules.

## Architecture

`clash_config.ini` has three logical sections:

1. **`[common]`** — Global flags (rule generator toggle, overwrite behavior)
2. **`[proxy_group]`** — Proxy group definitions using `custom_proxy_group` directives with regex-based node selection
3. **`[ruleset]`** — Ordered ruleset entries mapping traffic categories to proxy groups, sourced from [Blackmatrix7's ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) repository

## Key Conventions

- Ruleset sources use raw GitHub URLs from the `blackmatrix7/ios_rule_script` Clash rule format (`rule/Clash/<Service>/<Service>.list`)
- Proxy group node matching uses regex patterns (e.g., `[]^(.*)(US|United States|SG|Singapore)(.*)$`)
- Rule evaluation is order-dependent: more specific rules (LAN, WeChat direct) come before broad categories (China IP GEOIP), with `MATCH` as the final fallback
- Comments use INI-style `;` prefix with Chinese descriptions
