Modules’ runtime configuration parameters need to be managed via a standard mechanism so that the assembled modules provide the desired simulation.

- Module configuration is exposed via DDS
- Modules publish their current config
- Module Configurator connects to system and publishes updates to module configs (with PKI signature, or at least strict version checking)