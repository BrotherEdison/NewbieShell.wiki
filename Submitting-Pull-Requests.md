So you want to add your custom feature? Want to fix a bug? Read this tutorial!

As you probably know, NewbieShell is written in `bash(1)`. There are plenty of resources on learning Bash, but a personal recommendation is the [Bash Guide for Beginners](http://www.tldp.org/LDP/Bash-Beginners-Guide/html/index.html).

Once you've got some basic knowlege, there are some conventions on programming in Bash. I will list some of the ones specific to NewbieShell:

1. Don't use \`...\` when getting command output. This is a deprecated feature carried over from `sh(1)`. Instead, use `$(...)`.
2. Quote variables whenever possible. This prevents word globbing. Example: `"$..."` as opposed to `$...`.
3. When using `if`, place the `then` on the same line. Example: `if [ -f "$FILE" ]; then` as opposed to `if [ -f "$FILE" ] <newline> then`
4. When declaring functions, use `funct() {` instead of `function funct {`.
5. When using `trap(1)`, use the functions defined in `net/newbieshell/bootstrap/preLaunch.sh` for specific actions. Most of the signals will result in termination; however, some signals that are not implemented will be ignored.

Now, on actually submitting the pull request.

* The title should be specific about the changes made in the pull request.
* Do not _ever_ send a pull request to `master`. The `master` branch's HEAD is for the latest release. When in doubt, send to `develop`.
* We may ask you to revert certain commits. This is OK; sometimes PRs are denied completely.