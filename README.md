# Android Cloud (temporary GitHub Actions session)

A proof-of-concept Android emulator that can be viewed and controlled from a browser on an Android phone or laptop. It uses a GitHub-hosted Ubuntu runner, Android Emulator, scrcpy, noVNC, and Tailscale Serve.

## Important limitations

- Temporary session only. The workflow has a 45-minute job timeout and ends when cancelled or when GitHub terminates it.
- GitHub-hosted runners have finite resources. The emulator uses software rendering (SwiftShader); no dedicated gaming GPU is provided. Fast 3D games and Minecraft may be slow or unusable.
- Hosted-runner virtualization is not guaranteed for every emulator configuration. If the emulator fails to boot, inspect the Actions logs. This workflow cannot force hardware acceleration.
- The workflow does not provide game licenses or install paid games. Use only apps and accounts you are authorized to use.
- GitHub Actions quotas, account limits, and policy terms apply. Do not attempt to evade time or usage limits.
- Browser access is private to your Tailscale network. Install and sign in to Tailscale on both the phone and laptop. This is not a public website.

## Repository contents

```text
.github/workflows/android-cloud.yml
README.md
.gitignore
```

## Setup

### 1. Set up Tailscale

1. Create or sign in to your Tailscale account.
2. Install Tailscale on your Android phone and laptop. Sign both devices into the same tailnet.
3. In the Tailscale admin console, enable HTTPS certificates / MagicDNS if prompted for Tailscale Serve.
4. Create an **ephemeral, tagged auth key** for a tag you control (for example `tag:github-runner`). Restrict the tailnet policy so only your own devices/users can access the runner. Do not use a reusable, untagged, or broadly shared key.

Documentation: https://tailscale.com/kb/1085/auth-keys/ and https://tailscale.com/docs/features/tailscale-serve

### 2. Add GitHub Actions secrets

In the repository, open **Settings → Secrets and variables → Actions → New repository secret** and add:

- `TAILSCALE_AUTH_KEY`: the ephemeral tagged auth key.
- `ANDROID_VNC_PASSWORD`: a unique password of at least 12 characters. Do not reuse your GitHub or Tailscale password.

Never put secrets directly in YAML or commit them to Git.

### 3. Start a session

1. Open the repository's **Actions** tab.
2. Select **Android Cloud (temporary session)**.
3. Select **Run workflow**.
4. Wait for the emulator and Tailscale Serve setup to complete.
5. In the workflow log, find the private `https://…ts.net` address printed under **PRIVATE ANDROID BROWSER SESSION**.
6. Make sure Tailscale is connected on your phone or laptop, then open that HTTPS address in a browser.
7. In noVNC, select **Connect** and enter the value of `ANDROID_VNC_PASSWORD`.

The browser displays a VNC view of the scrcpy window. Tap/click and drag to send pointer gestures; use a physical keyboard on the laptop for keyboard input. Browser touch behavior varies by device and browser.

## Stop the session

Use **Actions → running workflow → Cancel workflow**. The workflow cleanup stops the Tailscale Serve configuration and background processes. The ephemeral Tailscale node should expire according to your tailnet's device/key settings; remove it manually from the Tailscale admin console if it remains.

## Troubleshooting

- **No ts.net URL:** check that the auth key is valid, ephemeral, tagged, and permitted by your tailnet policy. Confirm HTTPS certificates/MagicDNS are enabled.
- **Tailscale Serve fails:** inspect the Serve status output and Tailscale documentation. Do not replace Serve with Funnel or expose ports publicly.
- **Black screen / emulator boot failure:** inspect the emulator action logs. Hosted-runner virtualization and graphics support are not guaranteed.
- **noVNC connects but no Android screen:** inspect the temporary logs for scrcpy and x11vnc. Confirm the emulator completed booting.
- **Lag:** lower scrcpy max size, FPS, and bitrate in the workflow. This reduces bandwidth/CPU use but does not add GPU acceleration.
- **Touch does not work:** try another browser or use a laptop mouse. VNC pointer input is not identical to native Android touch latency.

## Security notes

- Do not enable Tailscale Funnel or public sharing. This interface controls an interactive Android device.
- Keep the Tailscale auth key and VNC password in GitHub Secrets only.
- Restrict tailnet access to devices and people you trust. Anyone who can reach VNC and knows its password can control the emulator.
- The workflow grants no repository write permission and does not expose ADB to the network.
