<img src="https://raw.githubusercontent.com/maptiler/maptiler-sdk-kotlin/main/Examples/maptiler-logo.png" alt="Company Logo" height="32"/>

# Create a native mobile app with great maps

The goal of this repo is to leverage the web stack we are already familiar with (TS/JS, CSS, ViteJS) along with [MapTiler SDK](https://docs.maptiler.com/sdk-js/) to create an actual native mobile app that can be pushed to Apple AppStore and Google Play.

For this project, we started from the [ViteJS Vanilla TypScript sample project](https://vitejs.dev/guide/#trying-vite-online), and then followed [the Ionic Capacitor instructions](https://capacitorjs.com/docs/getting-started#add-capacitor-to-your-web-app) to give our project mobile super powers!

![](https://img.shields.io/badge/-white?style=for-the-badge&logo=javascript)![](https://img.shields.io/badge/-white?style=for-the-badge&logo=typescript)![](https://img.shields.io/badge/-white?style=for-the-badge&logo=ios&logoColor=333359)![](https://img.shields.io/badge/-white?style=for-the-badge&logo=android&logoColor=333359)

---

📖 [Documentation](https://docs.maptiler.com/sdk-js/) &nbsp; 🌐 [Website](https://www.maptiler.com/) &nbsp; 🔑 [Get API Key](https://cloud.maptiler.com/account/keys/)

---

<br>

<details> <summary><b>Table of Contents</b></summary>
<ul>
<li><a href="#-installation">Installation</a></li>
<li><a href="#-basic-usage">Basic Usage</a></li>
<li><a href="#-related-examples">Examples</a></li>
<li><a href="#-reference">Reference</a></li>
<li><a href="#-support">Support</a></li>
<li><a href="#-contributing">Contributing</a></li>
<li><a href="#-license">License</a></li>
<li><a href="#-acknowledgements">Acknowledgements</a></li>
</ul>
</details>

<p align="center">   <img src="./images/safe.png" alt="Demo Screenshot" width="80%"/>  <br />  <a href="https://docs.maptiler.com/sdk-js/examples/mobile-pwa/">See live interactive demo</a> </p>
<br>

## 📦 Installation

Clone the repository and install the dependencies

```shell
git clone https://github.com/maptiler/maptiler-mini-mobile-app.git
cd maptiler-mini-mobile-app
npm install
```

<br>

## 🚀 Basic Usage

To run the application, you need to configure your API key and build the project.

1. **Configure API Key**: Rename the `.env.sample` file to `.env` and replace `YOUR_MAPTILER_CLOUD_API_KEY` with your [actual key from MapTiler](https://cloud.maptiler.com/account/keys/).
1. **App Configuration**: Modify `capacitor.config.ts` to update the app name, ID, etc.
1. **Run in Development**:

   ```shell
   npm run dev
   ```

   To run directly on ios in terminal type `npx cap run ios`, or type `npm run open-xcode` to open the iOS project.

1. **Build & Sync**: To prepare the native project (Android/iOS):
   ```shell
   npx npm run build
   npx cap sync
   ```

You can then tune a few things. For instance, the target iOS version:
![](./images/ios_version.png)

If you plan to distribute your app, you will also have to deal with **signing** by associating it to a **Team**:
![](./images/team.png)

on the left-side menu `App/App/Assets`, you can change the icon of your app. Simply drag-n-drop an non-transparent image in the icon frame:
![](./images/icon.png)

<br>

## 💡 Related Examples

- [How to create a mobile app (PWA) with MapTiler SDK JS](https://docs.maptiler.com/sdk-js/examples/mobile-pwa/)

Check out the full list of [MapTiler examples](#)

<br>

## 📘 Reference

For more detailed information, please refer to the documentation:

[MapTiler Mobile Development Guides](https://docs.maptiler.com/guides/maps-apis/maps-platform/how-to-build-mobile-apps-with-maps-using-sdk/)

### Mobile-friendly geolocation

The geolocation control originally available in MapTiler SDK is web-specific and even though it will work when encapsulated into a mobile app, using it will trigger two user-agreement panel: one at the web-view level, and the next at system level. A more elegant way to do is to use `@capacitor/geolocation`, an official plugin that uses directly the geolocation from the system. We had to modify the settings of the native projects (both Android and iOS) to grant the app the permission to use geolocation. You can read more about this on [the plugins's page](https://capacitorjs.com/docs/apis/geolocation).

To make it simpler to integrate, we have created a SDK-friendly control that you find in `src/universalgeolocatecontrol.ts`. Note that this also works in a regular web page as te plugin provides a complete fallback.

### Safe insets

The _safe insets_ are the margins that need to be put so that the content you display on screen does not step on the system display such as the status bar on top or the bottom menu on iOS. They are defined as CSS environment variables that you can directly leverage in your styling.

For instance, MapTiler SDK and MapLibre stylesheet define few classes that apply to the _controls_ called `.maplibregl-ctrl-yyy-xxx`. Our mobile app can define more properties to these classes in order to prevent the visual elements to clash with the system display. Let's add these lines to `src/style.css`:

```css
.maplibregl-ctrl-top-right {
  top: env(safe-area-inset-top);
}

.maplibregl-ctrl-top-left {
  top: env(safe-area-inset-top);
}

.maplibregl-ctrl-bottom-right {
  bottom: env(safe-area-inset-bottom);
}

.maplibregl-ctrl-bottom-left {
  bottom: env(safe-area-inset-bottom);
}
```

And let's make sure our app's `viewport` has the following attributes in the `index.html`:

```html
<meta
  name="viewport"
  content="viewport-fit=cover, width=device-width, initial-scale=1.0, minimum-scale=1.0, maximum-scale=1.0, user-scalable=no"
/>
```

Here is the result:

| ❌ Without safe insets   |  ✅ With safe insets   |
| ------------------------ | :--------------------: |
| ![](./images/unsafe.png) | ![](./images/safe.png) |

> **Note:** the _safe insets_ values will be `0` in a web browser, so it will not impact your layout to include them in all cases.

### Modify the source

The project itself reuses the structure of the ViteJS boilerplate, meaning the project source is located in the `src/` directory and can be ran in a regular web browser:

- in dev/watch mode: `npm run dev`
- build a production bundle: `npm run build`

After building the project for production, ViteJS lets you use the command `npm run preview` to run the prod locally.

### Update the mobile app

Both mobile projects (XCode workspace and Android Studio Workspace) need to be updated after the web project has been built for production. To make this happen:

```bash
npm run sync
```

If you move your focus back to XCode or Android Studio, you may see a popup asking if you want to refresh the project based on the updates, select "yes" (or "Read from disk" in XCode).

Then the projects in XCode and Android Studio will need to be built again and finally, your latest changes should show.

### What about PWA?

[Progressive Web Apps](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps) are web apps hosted online, like any website, but they are shipped with a few extra settings in a _manifest_ file. We are not going to cover this here, but it's worth mentioning that your web app does **not** need to comply to the PWA set of rules to be wrapped inside a native mobile app with Capacitor. Those are two very different things, both with their _pros_ and _cons_.

That being said, with this project as a starter (or any Capacitor app), you could could develop with a single codebase an app that is fully:

- a web app hosted online and people visit with a regular web browser
- a PWA that people can turn into a semi-app (in some condition: Android, EU-iPhone, etc.)
- a Capacitor-powered native web app wrapped to distribute on Apple AppStore and Google Play

<br>

## 💬 Support

- 📚 [Documentation](https://docs.maptiler.com/sdk-js/) - Comprehensive guides and API reference
- ✉️ [Contact us](https://maptiler.com/contact) - Get in touch or submit a request
- 🐦 [Twitter/X](https://twitter.com/maptiler) - Follow us for updates

<br>

---

<br>

## 🤝 Contributing

We love contributions from the community! Whether it's bug reports, feature requests, or pull requests, all contributions are welcome:

- Fork the repository and create your branch from `main`
- If you've added code, add tests that cover your changes
- Ensure your code follows our style guidelines
- Give your pull request a clear, descriptive summary
- Open a Pull Request with a comprehensive description

<br>

## 📄 License

This project is licensed under the BSD 3-Clause License – see the [LICENSE](./LICENSE.txt) file for details.

<br>

## 🙏 Acknowledgements

This project is built on the shoulders of giants:

- [MapTiler SDK JS](https://docs.maptiler.com/sdk-js/) – The open-source mapping library
- [Ionic Capacitor](https://capacitorjs.com/) – A cross-platform native runtime for web apps

<br>

<p align="center" style="margin-top:20px;margin-bottom:20px;"> <a href="https://cloud.maptiler.com/account/keys/" style="display:inline-block;padding:12px 32px;background:#F2F6FF;color:#000;font-weight:bold;border-radius:6px;text-decoration:none;"> Get Your API Key <sup style="background-color:#0000ff;color:#fff;padding:2px 6px;font-size:12px;border-radius:3px;">FREE</sup><br /> <span style="font-size:90%;font-weight:400;">Start building with 100,000 free map loads per month ・ No credit card required.</span> </a> </p>

<br>

<p align="center"> 💜 Made with love by the <a href="https://www.maptiler.com/">MapTiler</a> team <br />
<p align="center">
  <a href="https://www.maptiler.com/">Website</a> •
  <a href="https://docs.maptiler.com/sdk-js/">Documentation</a> •
  <a href="https://github.com/maptiler/maptiler-mini-mobile-app/">GitHub</a>
</p>
