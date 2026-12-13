---
title: macOS
layout: default
parent: Device Setup
grand_parent: Installation
nav_order: 2
---

### Requirements

- Apple Silicon device running Big Sur or above

----

### How To

You need a paid API key first: see [Getting Your API Key] below.

1. Download latest Exeggcute kernel extension and [install] it.  **Needed for the docs: a link to where it's downloaded.**
2. Download latest Exeggcute binaries for macOS.  **Needed for the docs: a link to where they're downloaded.**
3. Place your Exeggcute [configuration] file in the same directory
4. Download latest supported [Pokémon GO decrypted IPA], rename it to zip and extract it.  **Needed for the docs: the store now asks you to sign in before it lists anything.  Where does a user get an account there, and where is the supported game version posted?**
5. Launch Exeggcute: `<exeggcute> <extracted_pogo_ipa>/Payload/PokmonGO.app`

----

### Getting Your API Key

One API key covers every platform (see [Mapping Tiers] for the prices).  These steps come from the `#faq` channel of the Exeggcute Discord, as of December 2026:

1. Join the Exeggcute Discord with Exeggcute on Discord, in this site's menu (the server is named 404NameNotFound), and DM jorg to enroll.  He creates your key by hand and opens the members' channels.  New users start at 5 workers or more.  There are no free trial keys: you buy the 10-worker subscription, and jorg refunds it if Exeggcute doesn't meet your expectations.
2. DM the bot Hannah Montana `!auth key info`.  Its answer shows your key, its worker count and when it expires.  Before you pay, a new key shows Workers 0 / 0 and Expiration "Expired".  That is normal for a key with no subscription yet.
3. Click the key in the bot's answer.  It opens your subscription page on gocheats.club, where you pay through Stripe.  Once paid, the page shows the subscription as Active with the date it runs to, and its `Manage billing` button opens Stripe's billing portal.  The `#faq` says that is also where you change the worker count later, prorated.
4. Put the key in your [configuration] file as `api_key`.

`!auth keys reset` frees the device slots your key has used.  When a subscription lapses, the bot takes away the members' channels after a few days' grace, and you DM jorg to get them back, even after you renew.

{: .highlight-title }
> Keep your key private
>
> The bot's answer shows your whole key, and the subscription page's address ends with it.  Anyone with either one can use your key or open your billing, so keep them out of any screenshot you share when asking for help.

----

### How To (Kernel Extension)

1. Boot your device in recovery mode, then open terminal from the `Options` menu
2. Enable third-party kernel extensions: `bputil -k -c`
3. Disable System Integrity Protection: `csrutil disable`
4. Reboot your device normally
5. Disable codesign enforcement: `sudo nvram boot-args="cs_enforcement_disable=1 amfi_get_out_of_my_way=1"`
6. Install Exeggcute's kernel extension: `sudo cp -r <Exeggcute.kext> /Library/Extensions/`
7. Open `System Preferences` and allow Exeggcute's kernel extension
8. Reboot your machine again when prompted to do so
9. Finally, load kernel extension: `sudo kextload /Library/Extensions/Exeggcute.kext`

{: .highlight-title }
> Warning
>
> Loading kernel extensions on macOS requires to reduce the overall security of the operating system; keep this in mind in case you're planning to run Exeggcute on your personal device.

{: .note }
> If you're experiencing apps crashing after disabling System Integrity Protection, you can try adding this additional boot-arg: `ipc_control_port_options=0`

----

### Running multiple instances

As Exeggcute runs in headless mode, it's totally possible to launch multiple instances:

{% highlight bash %}
  ./exeggcute {OPTIONS} app_bundle
  OPTIONS:
      -h, --help                             Display this help menu
      -n[name], --name=[name]                Instance name
      -i[instance], --instance=[instance]    Instance number                (default: 1)
      -w[workers], --workers=[workers]       Override workers number        (optional)
      -c[config], --config[config]           Override config path
      app_bundle                             Path to the PokmonGO.app bundle
{% endhighlight %}

For example, the following commands can be used to launch 2 different Exeggcute instances that will be automatically restarted in case of crashes:

{% highlight bash %}
# Run instance 1 with number of workers specified in config.json
pm2 start "<exeggcute> --instance=1 <extracted_pogo_ipa>/Payload/PokmonGO.app" --name "Alpha"

# Run instance 2 with a custom number of workers
pm2 start "<exeggcute> --instance=2 --workers=50 <extracted_pogo_ipa>/Payload/PokmonGO.app" --name "Beta"
{% endhighlight %}

[install]: #how-to-kernel-extension
[Getting Your API Key]: #getting-your-api-key
[Mapping Tiers]: {% link docs/installation/mapping-tiers.md %}
[configuration]: {% link docs/installation/device-setup/configuration.md %}
[Pokémon GO decrypted IPA]: https://armconverter.com/decryptedappstore/us/pokemon%20go
