<sub>🇬🇧 English · [🇩🇪 Deutsch](Anmeldung-im-Browser)</sub>

Some websites let you sign in with an SSH signature instead of a password. The browser extension connects these sites to GrabSHellAgent.

![The agent asks which key to sign in with](images/en/agent-login.webp)

## Set up

1. Install [GrabSHellAgent](GrabSHellAgent-at-a-glance). If Firefox is installed, the installer offers the Firefox extension on its last page. It is signed by Mozilla.
2. Confirm the installation in Firefox.
3. On the website you want, open the extension's popup and allow the site.

The extension only runs on sites you allowed this way. For Chrome and Edge, the extension is in the [Chrome Web Store](https://chromewebstore.google.com/detail/grabshellagent/gbmbjhophcgbipnikccchegkgcifjhak). Edge asks whether to allow extensions from other stores: confirm this.

## Sign in

1. The website asks you to sign in with an SSH key. A button with the agent's icon appears next to it.
2. Click it. The agent shows the site's address and your keys.
3. Choose the key and click **Log in**.

The site gets your public key and exactly one signature. The first time, the agent also asks whether this really is the site you want to sign in to, and remembers the connection.

## Create an account

Registering works the same way: You check the name and create the account on the site. The public key is stored there.

## Manage allowed sites

In the agent, **Web sites** shows all sites that may ask for a login with a key. If you remove one, it has to be allowed again.

## Security

- A signature is only valid for one login on one site.
- The signature's namespace is bound to the sites you allowed.
- The private key never leaves the agent. That's why sites that want you to upload a key file aren't supported.

---
<sub>This page in 24 languages, together with GrabSHell, at [docs.grabdev.net](https://docs.grabdev.net/en/agent/browser.html).</sub>
