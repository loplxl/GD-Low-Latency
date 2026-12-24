<strong><h1 align="center">Geometry Dash Low Latency</h1></strong>

<h2 align="center">If this guide is of any use to you, please consider giving the repository a star on GitHub to give us a little reputation boost! Feel free to make a pull request to improve the quality of this guide and to suggest any improvements!</h2>

<strong><h1 align="center">Disclaimer</h1></strong>
<h2 align="center">This is a community project, this guide is made from knowledge the contributors happened to have, we do not have any specialised hardware to test the validity of these claims; they are generally true and we would never put something to misguide you.</h2>

<strong><h1 align="center">Contributors (much love)</h1></strong>
<p align="center">
    <a href="https://github.com/loplxl/GD-Low-Latency/graphs/contributors">
      <img src="https://contrib.rocks/image?repo=loplxl/GD-Low-Latency" />
    </a>
</p>

This repository is dedicated to lowering latency, with specifics for Geometry Dash, however many of these methods can be applied elsewhere.

There are three sections, [General](#general), [Windows](#windows) and [Linux](#linux). General contains things to know, not necessarily instructions on how to do them.

The term **click-to-photon latency** will be used throughout this guide, which refers to the time between your click to when you visually see it. The term **input latency** refers to your input device's latency, not including your monitor or Operating System's role in your **click-to-photon latency**.

Before the guide starts, I would like to make note of Electrical Click-To-Photon Latency, which makes click-to-photon latency feel very inconsistent. Common causes include but are not limited to bad power supplies and bad house electrical wiring. If you face Electrical Click-To-Photon Latency, I would recommend testing your latency at a time of day where most people will not be using any power, or a different electrical outlet in your residence, preferably one which would use different wiring to your usual outlet.

<strong><h1 align="center">General</h1></strong>

All of these should be applied regardless of Operating System:

<h2 align="left">Use Click Between Frames</h2>

Click Between Frames (CBF) is a great piece of software, it changes the only physical factor to latency to be your input device. However, input latency is only one part of the issue; visual latency and clarity is equally important and much harder to optimise.

Other mods exist such as Superb Input Precision, but most of these mods aren't approved for the Pointercrate Demonlist so I will not be advising to use them here.

<h2 align="left">Enable Variable Refresh Rate</h2>

Variable Refresh Rate (VRR)'s name can vary, G-Sync on NVIDIA GPU, FreeSync on AMD GPU and generally, Adaptive Sync.

VRR can reduce click-to-photon latency by standardising when frames are displayed. V-Sync waits for frames and without any syncing, your monitor just displays whatever it gets when it can, which increases click-to-photon latency.

VRR instead changes your refresh rate dynamically dependent on when your GPU produces frames to use, which can reduce click-to-photon latency and click-to-photon latency variance by quite a decent amount. This requires you to set your FPS to an achievable, consistent value which is a multiple of your monitor's refresh rate; there is no need to set it above your monitors refresh rate.

The advantages of VRR are:

1. Reduced power consumption: You don't have to set your max FPS extremely high to reduce tearing, instead you set it to your monitor's refresh rate.
2. Reduced click-to-photon latency variance
3. No screen tearing: Screen tearing comes from the refresh rate not being synced to the frames being produced, but the dynamic refresh rate is always synced.

[source](https://marco-nett.de/blog/measuring-input-latency-on-linux-x11-vs-wayland-vrr-dxvk/)

<h1 align="left">Input Device</h1>

<h2 align="left">Connectivity</h2>

Input devices may come wired or wireless (always avoid Bluetooth). Some implementations of wireless connectivity are better than the provided wired option, such as Razer's Hyperspeed Wireless.

I recommend you to research latency for your input device; [RTINGS](https://www.rtings.com/) was a go-to for this sort of information, but sadly they turned to a yearly subscription. If your input device was on RTINGS before March 31st 2026, it may be accessible from the [Internet Archive](https://archive.org/), find the URL on RTINGS and paste it into the URL search (not the center search). You may get an error saying that archive.org is temporarily offline upon searching, but I tried for a second time and it succeeded.

Another great site you can use is [EyeJokerDB](https://eyejokerdb.com/en/), relatively easy to use; I would recommend it.

<h2 align="left">Switch Type</h2>

Switch type is one of the most important factors in an input device. In today's world, I would never recommend buying any keyboard for Geometry Dash which isn't magnetic. As of 20/12/2026 (dd/mm/yy), the Akko TAC75 HE is a great keyboard for it's price. You should check the aforementioned [EyeJokerDB](https://eyejokerdb.com/en/) for the current best for click-to-photon latency, but make sure you research to check the longevity of the product and its other specifications.

<h2 align="left">Magnetic Switch Choice</h2>

The [Wooting Switch & Soundtest Database](https://library.wooting.io/225eb39179848072869fdddc3b9ae808) is a very good database for comparing magnetic switches. (note that I think there is a typo in the Leobog Emperor switches, no way they have 3.4 gf bottom force).
Additionally, [EyeJokerDB](https://eyejokerdb.com/en/benchmarks/keyboard-switch) has a keyboard switch section which seems promising, but it is not as extensive as Wooting's yet on the quantity.
For Geometry Dash, the order of importance in a magnetic switch are in my opinion:

1. Bottom Force (gf)
2. Bottom Wobble
3. Travel (mm)
4. Top Wobble

The reason I chose this order is that high force switches will be straining on your hand to press and may result in more inconsistency on your physical side. Bottom wobble is also important as if you opt for low actuation, a high wobble may cause accidental releases or clicks when maintaining pressure. Travel is also important because a low travel allows for comfort when doing micro-releases as using rapid trigger for micro-releases can be uncomfortable, so minimising that is important. Top wobble is also not too important, but consistency between key presses is good to have.

It is up to you to choose what switch to use, it generally does not matter too much as long as the force isn't extremely high.

Personally, I have tried over 10 different switches, my top 2 are the Gateron Jade Attraction and Geonworks Raptor v2. I can recall trying Gateron Jade Pro, Gateron Jade Max, Gateron Jade Attraction, Wooting Lekker 60, OWLab TI HE (bad), Raptor v2, Gateron KS-20 Dual Rail Orange, stock white sayodevice switches (don't know name), Everglide Skyline, MMD C1.

They were all usable except for the OWLab TI HE, which I would like to advise against as for me they were getting stuck down after being pressed down.

The Jade Attraction has an extremely low bottom force of 30gf and 3.2mm of travel. There is also a very low bottom wobble (Wooting database says S-, but I cannot feel a difference between S and S- so I'd take that metric with a grain of salt). They were extremely hard to get used to, as its either 0mm down, or the full 3.2mm due to the exceptionally low bottom force, but I believe it was worth getting used to.

<h2 align="left">Magnetic Keyboard Configuration</h2>

Your magnetic switch input device should have software for configuration. The important settings are Polling Rate, Actuation Point, and Rapid Trigger release / trigger.

For the actuation point and rapid trigger settings, the best way to go about setting them is to put them as low as they can go while still being stable. They will take time to get used to and that's normal. Think about it like this, if you had 1 second of delay, you would have to consciously click 1 second early to account for the delay, so the minimal time between your finger hitting the key, and the key being considered pressed down is the best.

Polling rate is interesting, you have likely set it to the highest value without second thought because fast keyboard = good. However, depending on how high it goes; and your options, I would recommend reconsidering. 8000hz is very unnecessary and for most keyboards, adds extra variance. For a general rule of thumb, as of writing this you should set your polling rate as high as it goes with a ceiling of 4000. But for some keyboards, example, the Wooting 80HE, it's either 8000hz, or 1600hz, at this point, setting it to 1600hz would likely interfere more than having any positive impact, so I still choose 8000hz.

<h2 align="left">Keyboard Plate (for magnetic keyboards)</h2>

I thought I would mention this as I experienced an issue with it and I believe it is very important to acknowledge, specifically for Geometry Dash.

You should check what plate your keyboard comes with before purchase; on my Wooting 80HE, it came with a Polycarbonate plate stock, which was good for about a year of Geometry Dash, but eventually it started to bend, causing the magnets around the key I was pressing to also depress and often trigger, this lead to my CPS counter being inaccurate (hard for lists to verify legitimacy of a completion, you aren't visually pressing a key yet a key press is being sent), and depending on your key binds it may result in accidental releases or clicks. I had to purchase a separate Carbon Fiber plate which doesn't bend under the pressure so I don't have this issue anymore.

<strong><h1 align="center">Windows</h1></strong>

Rather than listing everything you could do for Windows (there is a LOT), I would rather point you towards Ameliorated Playbooks.

Playbooks are a collection of scripts that modifies Windows to improve performance, privacy and quality of life and are ran through [Ameliorated](https://amelabs.net/). Playbooks are open-source and you can extract them to inspect their contents by extracting them via 7-Zip using the password `malte` (the same for all Playbooks).

Finding a good Playbook is hard without extensive knowledge because of the sheer amount of misinformation going around. The most popular ones such as Atlas and ReviOS do little for performance as they mainly just debloat. Many of those mainly advertised as performance-focused are also quite bad, a few examples to this would be Synergy and FSOS-X as they barely have any sort of research put into them and are known to take from other Playbooks with essentially no thought put into it, leading to terrible support, a plethora of bugs, and in general, a terrible product. Personally, I recommend using ShimmerOS (link below), it is a product of over a year of Chr's extensive research on Windows internals.

But of course, there is no singular custom OS which is the best for everyone, we all have our own individual needs, here is a list of some I recommend you to try, last updated 20 / 12 / 2026 (dd / mm / yy): (These are Chr's only recommendations)

1. [ShimmerOS](https://github.com/u-chr/ShimmerOS) ([Discord](https://dsc.gg/ShimmerOS))
2. NovaOS ([OS Discord](https://discord.gg/dAMZWBCYRX)) ([Services Discord](https://discord.gg/novaa))

<strong><h1 align="center">Linux</h1></strong>

Syzzi has a great guide for Linux too, which I will link [here](https://github.com/theyareonit/linux-gaming-optimization). I recommend checking it out too. His guide has stuff such as disabling mitigations which is bad for security but good for performance, if you don't mind taking a loss for some performance, you will find useful stuff in there.

If you are experincing unreasonably high latency, the culprit for increased click-to-photon latency on Linux may be:

1. Poorly set up graphics drivers

2. Compositor forcing V-Sync

3. Geometry Dash running through XWayland

There are also [distro-specific instructions](distro-specific) for the following distros:

- [NixOS](distro-specific/NixOS/NixOS.md)

<h1 align="center">Sections</h1>

- [1. Graphics Drivers](#1-graphics-drivers)
- [2. The Kernel](#2-the-kernel)
- [3. Proton](#3-proton)
- [4. Enabling Tearing on Wayland](#4-enabling-tearing-on-wayland)
- [5. Environment Variables](#5-environment-variables)
- [6. Ananicy-Cpp](#6-ananicy-cpp)
- [7. Power Profile](#7-power-profile)
- [8. Scheduler](#8-scheduler)
- [9. Backporting](#9-backporting)

<h1 align="center">1. Graphics Drivers</h1>

The single most important part of this guide.

This is a pretty long topic so for this step you should check out this guide instead:

https://github.com/lutris/docs/blob/master/InstallingDrivers.md

I would highly recommend testing a desktop environment using X11 if you use an NVIDIA GPU over Wayland as it may deliver better performance and latency.

If you do decide to use X11, you can skip the "Enabling Tearing" step and disable the compositor in the settings app instead.

<br>
<h1 align="center">2. The Kernel</h1>
If you are on a gaming focused Linux distribution such as CachyOS, then you dont have to worry about this as they already use a custom kernel made for gaming specifically by default.

However, if you are not on one, then this might potentially make a noticeable difference in system performance, stability, responsiveness and latency.

Some gaming focused custom kernels include CachyOS, Xanmod, Liquorix and Zen.

<br>
<h1 align="center">3. Proton</h1>
Similar to using a custom kernel, using a custom Proton build such as Proton-GE or CachyOS's Proton will provide you better performance all around and allow the usage of some environment variables such as PROTON_ENABLE_WAYLAND to avoid XWayland if you're on Wayland.

Proton 11 requires another [environment variable](#5-environment-variables) to be compatible with CBF, if you don't want to do that then Proton 10 sunset (latest) works fine too.

<br>
<h1 align="center">4. Enabling Tearing on Wayland</h1>
You can search for instructions on how to do this for your desktop environment if it is not mentioned here. (maybe make a PR? :D)

Documented:

- [KDE Plasma](#kde-plasma)
- [Hyprland](#hyprland)
- [Niri](#niri)

You will need a text editor. The examples use Nano, which is common and easy to use. Run it with:

```
sudo nano <file>
```

Where `<file>` is the file you want to edit. `sudo` can generally be omitted if the file is in your home directory. You can also replace `nano` with a text editor of your choice; most distros have `vim` preinstalled.

To exit, do `Ctrl+X`. This will exit Nano if no changes were made.

If changes were made, save them with `Y, Enter` or discard them with `N`.

Now that you have your text editor ready, follow the steps based on your desktop environment

<br>
<h2 align="left">KDE Plasma:</h2>

First, enable the **"Allow tearing on full-screen applications"** option in Display Configuration.

Then, using your text editor, put this in your /etc/environment file:

```
KWIN_DRM_NO_AMS=1
```

Afterwards, in your start menu search up **"Window Rules"** and open it.

Click **"Add New..."** and set Window Class to **"Exact match"** and enter **"steam_app_322170"** into the text box, then click **"Add Property"** and add the **"Allow Tearing"** property and make sure Allow Tearing is set to **"Force"** then finally click on **"Apply"**.

<br>
<h2 align="left">Hyprland:</h2>

**NOTE: This section has not been thoroughly tested, it may be incorrect.**

Using your text editor, put this in your /etc/environment file:

```
Direct_Scanout=1
```

Afterwards go into your `~/.config/hypr/hyprland.conf` config file, find the allow_tearing variable and set it to true.

After that, right outside of the bracket, put the following:

```kdl
hl.window_rule({
    name  = "gd-hyprland-tearing",
    match = { class = "steam_app_322170" },
    immediate = true
})
```

It should now look something like this:

```kdl
general {
    allow_tearing = true
}

hl.window_rule({
    name  = "gd-hyprland-tearing",
    match = { class = "steam_app_322170" },
    immediate = true
})
```

Make sure to run your game in fullscreen otherwise it will not work.

<br>
<h2 align="left">Niri:</h2>

Niri has no support for tearing, but [urayde's fork](https://github.com/urayde/niri) has experimental support. Use at your own risk.

Unfortunately, you'll have to build it from source, as there are no binaries available. After that you need to install it for your system, check your distribution's documentation for more details.

After installation, edit your `~/.config/niri/config.kdl` file. This can be done in one of two ways, so add the following to the file depending on what you want:

- Using window rules (tearing only when the specified windows (in this case, only Geometry Dash) are focused):

```kdl
window-rule {
  match app-id="steam_app_322170" is-focused=true

  allow-tearing true
}
```

- Forcing with debug options (tearing everywhere, however this is not meant for normal use):

```kdl
debug {
  force-tearing
}
```

<br>
<h1 align="center">5. Environment Variables</h1>

Use the following environment variables in your Geometry Dash launch options for the least latency:

To set environment variables in Steam, right click Geometry Dash in your library, click on properties and paste the following into your launch options:

```
PROTON_ENABLE_WAYLAND=1 PROTON_USE_NTSYNC=1 SDL_VIDEO_DRIVER=wayland SDL_VIDEODRIVER=wayland vblank_mode=0 WINEDLLOVERRIDES="xinput1_4=n,b" %command%
```

Proton 11 requires another environment variable to be compatible with CBF, explained in the next section. If you don't want to do that, Proton 10 sunset (latest) works fine too.

Explanation:

<table>
  <tr>
    <td align="center">PROTON_ENABLE_WAYLAND=1</td>
    <td align="center">Enables Wayland over X11 to avoid XWayland input lag overhead. You need a custom proton build to use this, such as GE or CachyOS's.</td>
  </tr>
  <tr>
    <td align="center">PROTON_USE_NTSYNC=1</td>
    <td align="center">NTSync is a kernel module to do some of the work that Wine does directly on the kernel, significantly reducing click-to-photon latency in some cases.</td>
  </tr>
  <tr>
    <td align="center">SDL_VIDEO_DRIVER=wayland<br>SDL_VIDEODRIVER=wayland</td>
    <td align="center">Forces SDL (2 and 3) apps to use Wayland back-end instead of defaulting to X11/XWayland. Without it, SDL uses X11 even under Wayland unless compiled otherwise.</td>
  </tr>
  <tr>
    <td align="center">vblank_mode=0</td>
    <td align="center">Does not allow the usage of VSync by forcefully disabling it driver side.</td>
  </tr>
  <tr>
    <td align="center">WINEDLLOVERRIDES="xinput1_4=n,b"</td>
    <td align="center">Required for the mod loader <a href="https://geode-sdk.org">Geode</a> to function.</td>
  </tr>
</table>

<h2>Proton 11 CBF compatibility</h2>

For Proton 11 to work with CBF, it requires linking the libevdev library to Geometry Dash, this is done through the `LD_PRELOAD` environment variable.

The preferred way of applying environment variables is through a wrapper script, so instead of doing 1 big line in the launch options, you do something like this: `~/gd.sh %command%`
A wrapper script allows doing logical decisions to choose what variables to apply and what to set them to.

My `gd.sh` script is inside the scripts folder of the repository, [here](scripts/gd.sh).

<br>
<h1 align="center">6. Ananicy-Cpp</h1>

Ananicy-Cpp is a system daemon that can automatically adjust the nice (priority) levels of applications.<br>
If you're on a "gaming focused" distro such as CachyOS then it will already be installed for you.<br>

TBD

<br>
<h1 align="center">7. Power Profile</h1>

TBD

<br>
<h1 align="center">8. Scheduler</h1>

Currently, scx_cosmos with the `-m performance -c 0 -p 0 -w` parameters (aka. low latency) tend to be great for low latency on most systems.

If you do not want to use external schedulers, BORE is also a great option.

<br>
<h1 align="center">9. Backporting</h1>

Through the use of launch options, you can conveniently backport to older versions (primarily because Geode isn't updated). You will need to specify the AppID and the Steam compatdata path (otherwise your Geometry Dash data won't transfer)

This is done in my `gd.sh` script [here](scripts/gd.sh) which you can run as launch options `/path/to/gd.sh %command%`

<p align="center">
 <a href="[https://www.star-history.com/?repos=snytex%2FAutoDeafen-Linux&type=date&legend=top-left](https://www.star-history.com/?repos=loplxl%2FGD-Low-Latency&type=date&legend=top-left)">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=loplxl/GD-Low-Latency&type=date&theme=dark&legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=loplxl/GD-Low-Latency&type=date&legend=top-left" />
    <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=loplxl/GD-Low-Latency&type=date&legend=top-left" />
  </picture>
 </a>
</p>
