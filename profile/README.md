<div align="center">
  <a href="https://fixapi.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/fixapi-wordmark-on-dark.svg">
      <img alt="FixApi" src="assets/fixapi-wordmark-on-light.svg" width="260">
    </picture>
  </a>

  <h3>Third-party integrations change, your code adapts</h3>

  <p>
    <a href="https://fixapi.ai">Website</a>
    &nbsp;·&nbsp;
    <a href="https://fixapi.ai/contact">Book a demo</a>
    &nbsp;·&nbsp;
    <a href="https://fixapi.ai/changelog">Changelog</a>
    &nbsp;·&nbsp;
    <a href="https://x.com/FixApi_ai">X</a>
    &nbsp;·&nbsp;
    <a href="https://www.linkedin.com/company/fixapi">LinkedIn</a>
    &nbsp;·&nbsp;
    <a href="https://www.instagram.com/fixapi.ai/">Instagram</a>
  </p>
</div>

<br>

FixApi watches the third-party APIs your product depends on. When a provider makes a breaking change that affects your code, FixApi finds the exact lines that call it, tests a fix against your own checks and hands it to you as a pull request.

Providers rename parameters, deprecate endpoints and replace SDKs on their own schedule. Nobody knows which files call the thing that changed, so teams often find out from a failed request in production. FixApi closes that gap.

### How it works

1. **Connect GitHub.** Install the GitHub App on the repositories you choose.
2. **Map your integrations.** FixApi finds every third-party API your code calls, through official SDKs and direct HTTP requests.
3. **Watch the providers.** Official OpenAPI specs, SDK releases and changelogs are checked for changes that touch your code.
4. **Test the fix.** The fix runs your existing CI, test, lint, type check and build commands in an isolated sandbox. It reaches you only if they pass.
5. **Review and merge.** High-confidence fixes arrive as pull requests. Anything less is held as a finding with its confidence and sources, and you can open the pull request from there.

### Built for teams that are careful with their code

- **You approve every change.** Fixes arrive on a new branch, or as a tested fix you apply yourself. Nothing is merged until your team merges it.
- **Least-privilege access.** You pick the repositories. In read-only mode FixApi never writes to them. With pull requests it can also create a branch and open a pull request.
- **Your code isn't kept.** Source code is used for the scan and not stored afterwards, and each organization's data is isolated.
- **Only what the fix needs goes to the model.** To write a fix, only the code around the affected call is sent to an AI model provider, never your whole repository.

### Availability

JavaScript and TypeScript, with Java and Ruby in beta. Providers include Stripe, OpenAI, Anthropic, Twilio, Slack, GitHub and more. We're onboarding teams in small batches: [create an account](https://fixapi.ai) or [book a demo](https://fixapi.ai/contact) to see FixApi on your own code.
