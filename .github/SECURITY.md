Maton takes the security of the Maton TypeScript SDK seriously.

If you believe you have found a security vulnerability in `@maton/sdk`, please report it to us privately through one of the following channels:

* Use this repository's [private vulnerability reporting][] feature.
  * Include a description of your investigation of the SDK's codebase and why you believe an exploit is possible.
  * Proofs-of-concept and links to specific code are greatly encouraged.

* Email **support@maton.ai** with the same information.

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

A dependency having a CVE does not mean `@maton/sdk` has a vulnerability. We use [`npm audit`](https://docs.npmjs.com/cli/commands/npm-audit) and dependency review to determine whether vulnerable code is actually reachable from the SDK. If you are reporting a dependency CVE, please include evidence that the issue is exploitable in `@maton/sdk`: a call chain into the affected symbols or a proof of concept. Reports that only list a dependency version and CVE without demonstrating impact will be closed.

Thanks for helping keep the Maton SDK and its users safe.

  [private vulnerability reporting]: https://github.com/maton-ai/maton-ts/security/advisories
