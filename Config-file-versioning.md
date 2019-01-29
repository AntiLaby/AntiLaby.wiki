### AntiLaby uses an config version identifier in order to update the configuration file after an update of AntiLaby to the current configuration format.
**You should never edit this value manually. This might result in a corrupted or reset of your configuration file.**

The config version is an integer. After every release with breaking config changes the configuration id will be incremented by one. The path to the config version identifier is `AntiLaby.ConfigVersion` should never change.

Here you can see the AntiLaby-version with the corrsponding config format version:

| AntiLaby version | Config format version   |
|------------------|-------------------------|
| 2.0.0            | 3                       |
| 1.11             | 2                       |
| 1.10             | 2                       |
| <1.10            | no value (handled as 1) |

More information about the configuration file: [[Configuration]]