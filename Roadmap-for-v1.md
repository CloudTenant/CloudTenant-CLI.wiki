Welcome to the CloudTenant-CLI Roadmap for v1!


CloudTenant-CLI is out for use, currently at v0.8.0 (development release). 

This CLI tool aims to help those who want to back up their data to their desired storage space (only S3 at this time).
In this current development version, only the base features that would allow a user to create and execute backup links were added, and automatic startup script generation has been implemented for Windows only.

For the first production version `v1.0.0`, only the following features are considered to be added

- **[Startup]** Implementing a native solution to generate a startup script for `linux` and `darwin` platforms;
- **[Startup]** The command that will be generated to create a startup behavior will also include a command to start the process immediately. In the current implementation, the process that will handle all backup links will only start at startup.
- **[Startup]** The command that will be generated to remove the startup behavior will also include a command to kill the current process
- **[Startup]** The `startup` command will be able to inform the user if the command has been executed previously and the process is active
- **[Sys Req]** Make the application run on other NodeJS versions prior to v14.14;

### Other features

If you have other features that you would like to see in the first production release, please add them in the next [discussion](https://github.com/CloudTenant/CloudTenant-CLI/discussions/categories/ideas-suggestions).






