<div align="center">

<a href="https://qkvm.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/qkvm/.github/main/profile/title-dark.png">
    <img src="https://raw.githubusercontent.com/qkvm/.github/main/profile/title-light.png" width="730" alt="qKVM. Every Machine on One Wall. Self-Hosted.">
  </picture>
</a>

<p>The live screen of every IP KVM and server you run, on a single page. Open source.</p>

<p>
  <a href="https://demo.qkvm.com"><img src="https://raw.githubusercontent.com/qkvm/.github/main/profile/button-demo-light.png" height="46" alt="Open the live demo"></a>
  &nbsp;
  <a href="https://github.com/qkvm/qkvm#run-it">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/qkvm/.github/main/profile/button-install-dark.png">
      <img src="https://raw.githubusercontent.com/qkvm/.github/main/profile/button-install-light.png" height="46" alt="Install qKVM">
    </picture>
  </a>
</p>

<p>
  <a href="https://qkvm.com"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://demo.qkvm.com"><b>Live demo</b></a> &nbsp;·&nbsp;
  <a href="https://docs.qkvm.com"><b>Documentation</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/qkvm/qkvm"><b>Source</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/qkvm/qkvm/releases"><b>Releases</b></a>
</p>

<a href="https://demo.qkvm.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/qkvm/.github/main/profile/hero-dark.png">
    <img src="https://raw.githubusercontent.com/qkvm/.github/main/profile/hero-light.png" width="100%" alt="The wall: fifteen machines with their live screens, their names and their state, and one of them in a window of its own.">
  </picture>
</a>

<p><sub>Shown: the live demo. Its machines are made up.</sub></p>

</div>

qKVM is a self-hosted screen wall and command center for IP KVMs and servers. One page shows
the live screen and the state of every machine you look after, and lets you act on one of
them or on many at once. It runs on your own computer and talks to each device directly, over
your LAN or Tailscale: no cloud, no account, no device limit.

<table>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/qkvm/.github/main/profile/shot-machine-dark.png">
        <img src="https://raw.githubusercontent.com/qkvm/.github/main/profile/shot-machine-light.png" width="100%" alt="One machine as large as the window, with its actions and a way into its own console.">
      </picture>
      <br><b>One Machine</b><br>
      As large as the window, with its actions and its own console a click away.
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/qkvm/.github/main/profile/shot-many-dark.png">
        <img src="https://raw.githubusercontent.com/qkvm/.github/main/profile/shot-many-light.png" width="100%" alt="Five machines ticked on the wall, and a bar that runs one action on all of them.">
      </picture>
      <br><b>Act on Many</b><br>
      Tick several, choose one action, confirm once.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/qkvm/.github/main/profile/shot-server-dark.png">
        <img src="https://raw.githubusercontent.com/qkvm/.github/main/profile/shot-server-light.png" width="100%" alt="A server's own tile: switched on, a warning, its temperatures and its fans.">
      </picture>
      <br><b>Servers</b><br>
      On the same wall, by their own controller: power, health, temperatures, fans.
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/qkvm/.github/main/profile/shot-accounts-dark.png">
        <img src="https://raw.githubusercontent.com/qkvm/.github/main/profile/shot-accounts-light.png" width="100%" alt="Settings: sessions, the recovery key, two-factor sign-in and the password.">
      </picture>
      <br><b>Accounts</b><br>
      Three roles, two-factor sign-in and a recovery key.
    </td>
  </tr>
</table>

### Run it

```
pip install qkvm
qkvm
```

Then open http://127.0.0.1:8787/. Or as a container:

```
docker run -d --name qkvm --restart unless-stopped -p 8787:8787 -v qkvm-data:/data qkvm/qkvm
```

The [documentation](https://docs.qkvm.com) has the rest: installing it, using it, keeping it
running, how it is protected.

### Works with

GL.iNet Comet and Comet X · PiKVM-style KVMs · JetKVM · servers with a management controller
(BMC) over Redfish, tested on real Gigabyte and ASRock Rack boards

### Found a security problem?

Please report it privately: the [security policy](https://github.com/qkvm/qkvm/security/policy)
says how.

---

<sub>© 2026 qKVM. Free software under the AGPL-3.0. <a href="https://pypv.com"><b>PyPV Python Platform Ventures</b></a>. qKVM is an independent project and is not affiliated with or endorsed by the makers of the devices it works with.</sub>
