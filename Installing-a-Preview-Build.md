# Installing a Preview Build

New versions are first published on the [Releases](https://github.com/molitar/host-imagus-bridge/releases) page, marked **Pre-release**, so they can be tested before they go to Mozilla. Once Mozilla has signed a version it appears on the add-on page and Firefox updates it by itself.

A preview build is **not signed by Mozilla yet**, so regular Firefox will not install it the normal way. You can still try it. HIB needs [Imagus Reborn](https://addons.mozilla.org/firefox/addon/imagus-reborn/) as well.

## Try it temporarily (works in every Firefox)

1. **Back up your settings first.** Click the HIB toolbar button, open **Tools** and choose **Save Settings**. The backup is kept as a dated bookmark in one HIB folder; restore it later with **Restore Settings**.
2. Download `host_imagus_bridge-<version>.xpi` from the Pre-release on the Releases page.
3. In Firefox open `about:debugging` and click **This Firefox** in the left column.
4. Click **Load Temporary Add-on...** and choose the downloaded `.xpi` file.
5. The add-on is now running. It stays loaded **until Firefox is restarted**; after a restart, load it again the same way (steps 3 and 4).

If you already have HIB installed from the Add-ons site, the temporary copy uses the same add-on ID. If anything looks wrong afterwards, remove the temporary copy on the `about:debugging` page and restore your backup with **Restore Settings**.

## Install it permanently (Developer Edition, Nightly or ESR only)

Firefox Developer Edition, Nightly and ESR can run unsigned add-ons:

1. Open `about:config` and accept the warning.
2. Search for `xpinstall.signatures.required` and set it to `false`.
3. Open the Add-ons page (`about:addons`), click the gear icon and choose **Install Add-on From File...**, then pick the `.xpi`.

Regular release Firefox ignores this setting. A preview build installs over 3.1.0, 3.0.x and 2.1.5 (the same add-on) and keeps your settings.

## The FFmpeg Companion (optional)

The companion is a separate download on the same Releases page (`HIB-FFmpeg-Companion-<version>.zip`). You do not need it to use HIB. See [[FFmpeg Companion]] for what it does and how to set it up.

## After installing

The site list is kept by the add-on. If a site no longer reacts, open the HIB toolbar button and check that **HIB is enabled on this site**, then follow the [[Tutorial]].
