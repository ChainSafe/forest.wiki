Recently accomplished:
- Release of Forest-0.3
- Support for NV16 (Skyr) and the [FVM](https://fvm.filecoin.io/https://fvm.filecoin.io/)
- More than a dozen typos removed from the documentation
- Support for exporting snapshots from the command-line
- Hosting of daily calibnet snapshots
- Significant refactoring and additional testing after moving code from Forest into the FVM
- Usability improvements (e.g., better logging, improved error messages)
- Automated testing of the Forest Docker image

In progress:
- Daily snapshots for mainnet
- Sync testing for PRs
- Debugging and Logging improvements
- Performance improvements (e.g., parallel header download and processing)
- Dependency management and removal of monkey-patched libraries
- A more elaborate, user-focused documentation

Future plans:
- Collect statistics about client versions in the Filecoin network
- Long-term testing of the Forest node to ensure it can withstand a production environment
- Improve Forest sync to allow transitioning between network versions (continuous operation)
- Ability to sync from genesis and provide snapshots