# ForestVPN

This app puts Home Assistant into your ForestVPN device network. Your phone and computer then reach it by name from
anywhere, with no open router port.

Help for this app: https://fvpn.net/help/home-assistant/ (questions: support@fvpn.net).

## Set it up

1. Install the app and press **Start**. To join without typing a code, fill in **Sign-in key** first (see below).
2. Without a key, open the **Log** tab. It shows a code. In the ForestVPN app on your phone go to
   **Devices > Add a device** (older apps: **Account > Add a device with a code**) and enter it. A new code is shown
   when the old one expires.
3. If your phone asks to allow the new device, tap **Allow**. Turn on **Device network** on the phone (older apps:
   **Connect my devices**).
4. In **Devices**, find the new device. Its name ends in `-forestvpn`, with `local` or eight letters and digits in front.
   Open it and rename it if you like: this changes only the label you see in the list, not the name you type. Under
   **Technical details** copy the **Full name** (Windows and Linux: **Name**). It ends in `.mesh.fvpn.net`. The
   **short name** is the part before the first dot, for example `a1b2c3d4-forestvpn`. If you installed the app again,
   the old device is still in the list: remove it.
5. Away from home, keep ForestVPN on. Take the address you use at home and put the new name in place of the old one,
   the part between `//` and the next `:` or `/`.
   - **In a web browser** use the short name, for example `http://a1b2c3d4-forestvpn:8123`. If it does not open
     (always so on Windows), use the **Address** shown under **Technical details** instead. Do not use the full name
     in a browser: a browser that has visited our website changes it to `https`, and the page does not open.
   - **In the Home Assistant companion app** use the full name, for example `http://<full name>:8123`. In that app
     open **Settings > Companion app**, tap your server, and put the address into **External URL** (iPhone) or
     **Home Assistant URL** (Android, under **Connection information**). The app asks you to allow a less secure
     connection because the address starts with `http`. The traffic between your devices is encrypted by ForestVPN.

   If your home address shows `:8123`, keep it. If it shows no number, add none. If it starts with `https`, keep
   `https`. You will then see a warning, because the certificate is for another name.
6. Switch on **Watchdog** on the app's **Info** tab. Home Assistant then starts the app again if the app stops.

**Do not post the log while it shows a code.** Whoever enters that code first links your Home Assistant to their
account, and can then reach your home. The log also shows the last four characters of your account number.

## Options

Both are on the **Configuration** tab.

### Sign-in key (`signin_key`, optional)

A key that joins this Home Assistant to your account with no code to type. Make it in the console at
https://console.fvpn.net: **Devices > Add a device > Server or container**. Choose **Only connect**, 1 server and a
short time.

To enter it: on the **Configuration** tab switch on **Show unused optional configuration options**, paste the key into
**Sign-in key**, press **Save**, then start the app.

- The key is used once. After that the app removes it from this field. Until then it is in your Home Assistant backups.
  If you switched on debug logging for the Supervisor, its log shows the key too.
- Copy the whole key. A key with a typing mistake is never used, and the log says so. An app that was never started
  stops until you correct it. An app that already works keeps running.
- If Home Assistant is already linked, a key typed here is not used and stays in the field: delete it and press
  **Save**.
- If the key cannot be used (expired, used up), the log says why and shows a code instead.

### Home networks (`home_networks`, optional)

Empty (the default): your devices reach only the Home Assistant machine.

Add your home network to also reach printers, cameras and the usual local addresses while you are away. It is usually
your router's address with 0 at the end: for a router at `192.168.1.1`, type `192.168.1.0/24`. Type it, press
**Enter**, press **Save**, then restart the app. Then tap **Allow** on a phone or computer that has been in your device
network for at least a day. The log says when the app waits for Allow and when the network is shared.

Write the network with a 0 at the end. `192.168.1.0/24` is right. `192.168.1.1/24` is your router's own address and is
refused. Only home networks are accepted. If one is refused, the log says why and no home network is shared.

If you tap **Refuse**, the app does not ask again, also after a restart. To be asked again: empty the list, press
**Save**, restart, type the network again, press **Save** and restart.

To stop sharing, empty the list, press **Save** and restart the app.

When you add or change the list, your devices are also offered the names of printers, TVs and shared folders on the
first network of the list this machine is in, under a name of its own that ends in `.home.arpa`. The same
**Allow** covers both.

A DNS program that listens on every address of this machine (the Dnsmasq app does by default) and this offer of names
do not go together. If one listens already, the app offers no names, and the log says so. Your home network is shared as
before. If you add one later and it says that port 53 is in use, empty the list, press **Save** and restart this app
first. After you remove that other program, the names come back once home_networks is saved anew: empty the list,
press **Save**, restart the app, type the network again, press **Save**, restart, and tap **Allow** again.

**After you get a new router, or move the box,** the app stops sharing. This protects the network the box is now in. To
share again: empty the list, press **Save**, restart the app, type the network again, press **Save**, restart, and tap
**Allow** again. In the new place, any change of the list shares it again, so empty it first.

### What can be opened here (`show_list`, optional)

On (the default): your other devices see what they can open on this machine. Off: they see no list, and what runs here
keeps running.

## What the app is allowed to do, and why

| Right | Why |
|---|---|
| Host network (`host_network`) | The tunnel has to live where Home Assistant listens, so that its name reaches it and your home network is the real one |
| Network administration (`NET_ADMIN`) | Create the tunnel, add its routes and the firewall rules of the device network |
| Tunnel device (`/dev/net/tun`) | The tunnel itself |
| Its own AppArmor profile | Limits the app to its own programs and files |

It does not ask for the Home Assistant or Supervisor API, your configuration folder, or any port, and it adds no web
page. It changes one thing about itself with no extra right: it removes a used sign-in key from its own options. Keep
**Protection mode** on.

## Know the limits

- Your own devices reach **every** service that listens on this machine, not only the web page: SSH and file sharing
  too.
- It works in the other direction as well: Home Assistant can reach your other devices too.
- The **Tailscale** app on the same Home Assistant can block this app. Then this app starts, but nothing reaches it. In
  the Tailscale app, switch on `userspace_networking`, or use only one of the two.
- A person you share this device with can reach it, but not your home network or your other devices.
- The internet traffic of Home Assistant does not change. The app connects to no ForestVPN location and uses none of
  your plan's connections. It does take one of your account's devices.
- This app counts as a box nobody sits at. It cannot add or remove devices, pay for anything or allow network requests.
- Home networks are IPv4 only.
- Home Assistant backups hold this device's identity. Keep them private. Restoring a backup onto a second machine while
  the first one runs makes a copy of the same device.
- Uninstalling deletes the app's data, but the device stays in your account. Remove it in **Devices**.

If a key or a backup gets into the wrong hands, someone can act as one of your devices: reach your other devices, use
your exits and shared networks, and see your device names. Turn the key off in the console and remove the device in
**Devices**.

## Licence

The app's files are under the MIT licence. The program inside is ForestVPN's `fv`, which includes work from
Cloudflare's boringtun (BSD-3-Clause) and other open source; see
[third-party notices](https://github.com/forestvpn/homeassistant/blob/main/THIRD-PARTY-NOTICES.md). The image also
holds Alpine Linux tools, each under its own licence.
