Notable updates( Forest v0.7.0 ):
- Support for Network Version 18.
- Automatic database garbage collection.
- A JavaScript console to interact with Filecoin API.
- Switched to ParityDb as the default backend for Forest daemon.

In progress:
- Daily snapshots for mainnet
- Sync testing for PRs
- Debugging and Logging improvements
- Dependency management and removal of monkey-patched libraries
- A more elaborate, user-focused documentation

Future plans:
- Collect statistics about client versions in the Filecoin network
- Long-term testing of the Forest node to ensure it can withstand a production environment
- Improve Forest sync to allow transitioning between network versions (continuous operation)
- Ability to sync from genesis and provide snapshots