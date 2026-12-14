### Architecture
I’ve often been asked what are Playwright, Playwright Test, and why it’s only available in TypeScript when you can test in other languages.

Playwright is actually made up of several tools:

- **Playwright** **Library****:** This is the heart of Playwright, enabling it to talk to different browsers. It can be used in several languages: TypeScript, Python, Java, .Net officially, but also Go, Ruby, and more thanks to open source language bindings. This library is used by many projects in different contexts because it only does browser automation, and does it well. No tests here.
    
- **Playwright** **Expect****:** These are the famous web-first assertions that help you to assert conditions linked with the DOM. Available in all supported languages, it can be used with different test frameworks. The TypeScript version is compatible with the expect library and usable with your preferred test runner: Jest, Vitest, Mocha, …
    
- **Playwright Test****:** This is Playwright’s test runner, which fetches and executes tests, creates reports, and handles parallelization and sharding. It’s a great, modern test runner that is tailored for Playwright. This component is only available for TypeScript. For other languages, it’s up to you to use a suitable test runner: JUnit, Pytest, MSTest, etc.
    
- **Codegen****:** The code generator that lets you record a user path and generate the corresponding code for several languages, whether for Playwright Library or Playwright Test.
    
- **Trace Viewer****:** It allows you to visualize the traces of an automation or a test. The tool is also available online

### Browsers

One important point to bear in mind is the browsers supported by Playwright. In fact, Playwright’s core principle is to test the web, on the major browser families.

![[Pasted image 20261214105046.png]]

As shown in Figure [1-1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_1_Chapter.xhtml#Fig1), Playwright supports three major browsers:

- **Chromium****:** Playwright supports Chromium, and browsers based on it: Chrome, Brave, Opera, Edge, ... This is made possible because Playwright uses the Chromium DevTools Protocol.[2](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_1_Chapter.xhtml#Fn2)
    
- **Firefox** is supported via a patched build and the Juggler protocol.
    
- **WebKit** is a special case, which is here for a very specific reason. Apple Safari is only available on iPhone, iPad, and macOS. To run macOS, you need to run it on a Mac. What’s more, it’s not legally possible to virtualize macOS by yourself.

So to have a browser that works on your machine (macOS, Linux, or Windows) and on your Continuous Integration, we’re going to use the best alternative: a browser made with the same building bricks as Safari.

Note - Playwright’s build of WebKit can be used in other contexts where you need a Safari-like browser. For instance, Cypress uses it for WebKit support (experimental).

Thanks to its approach, Playwright can automate the three main browser engines. The main drawback is that the browsers are bound to the version of Playwright you are installing. For example, it is impossible to test an older version of Firefox with the latest Playwright.

### Prerequisites

You’ll need an up-to-date version of Node.js, and the main operating systems are supported.

Here are the requirements as of today:[3](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_1_Chapter.xhtml#Fn3)

- Node.js 20+
    
- Windows 10+, Windows Server 2016+, or Windows Subsystem for Linux (WSL)
    
- macOS 14 Ventura, or later
    
- Debian 12+, Ubuntu 22.04, Ubuntu 24.04, on x86-64 and arm64 architecture
    

I suggest you recommend the Long-Term Support version of Node.js (LTS). If you are doing frontend or backend in JavaScript, that’s probably already the version you are using: the LTS version is the main version of Node.js, providing fixes to critical bugs for up to 30 months.

I highly recommend using nvm[4](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_1_Chapter.xhtml#Fn4) to install Node.js. It will allow you to install automatically Node.js and npm, update them, and switch versions on the fly to suit your needs.

Note

Only Debian 12 and 13 and Ubuntu 22.04 and 24.04 are officially supported.

However, derivatives of those distros such as Raspbian, KDE Neon, Linux Mint… are fine. If you are using something else, you still can resort to Docker.

Depending on your operating system, you’ll probably need a number of dependencies in order to run the browsers for our tests. Playwright downloads and installs for you its own browsers: Chromium, Firefox, and WebKit (like Safari).

On a fresh Debian image (Bookworm Slim), here’s what you get if you don’t install these dependencies but try to install the Playwright browsers.

![[Pasted image 20261214105257.png]]

Fortunately, there’s a command that will check these dependencies and install them if necessary. Note that this will ask for root access if needed.

```
npx playwright install-deps
```

If you don’t want Playwright to install the dependencies automatically for you, you can make a dry run. In this way, you can inspect what will be installed, copy-paste, modify, and adapt the command to manage it yourself.

```Cmdline
$ npx playwright install-deps --dry-run

sh -c "apt-get update&& apt-get install -y --no-install-recommends libasound2 libatk-bridge2.0-0 libatk1.0-0 libatspi2.0-0 libcairo2 libcups2 libdbus-1-3 libdrm2 libgbm1 libglib2.0-0 libnspr4 libnss3 libpango-1.0-0 libx11-6 libxcb1 libxcomposite1 libxdamage1 libxext6 libxfixes3 libxkbcommon0 libxrandr2 xvfb fonts-noto-color-emoji fonts-unifont libfontconfig1 libfreetype6 xfonts-scalable fonts-liberation fonts-ipafont-gothic fonts-wqy-zenhei fonts-tlwg-loma-otf fonts-freefont-ttf libcairo-gobject2 libdbus-glib-1-2 libgdk-pixbuf-2.0-0 libgtk-3-0 libharfbuzz0b libpangocairo-1.0-0 libx11-xcb1 libxcb-shm0 libxcursor1 libxi6 libxrender1 libxtst6 libsoup-3.0-0 gstreamer1.0-libav gstreamer1.0-plugins-bad gstreamer1.0-plugins-base gstreamer1.0-plugins-good libegl1 libenchant-2-2 libepoxy0 libevdev2 libgles2 libglx0 libgstreamer-gl1.0-0 libgstreamer-plugins-base1.0-0 libgstreamer1.0-0 libgudev-1.0-0 libharfbuzz-icu0 libhyphen0 libicu72 libjpeg62-turbo liblcms2-2 libmanette-0.2-0 libnotify4 libopengl0 libopenjp2-7 libopus0 libpng16-16 libproxy1v5 libsecret-1-0 libwayland-client0 libwayland-egl1 libwayland-server0 libwebp7 libwebpdemux2 libwoff1 libxml2 libxslt1.1 libatomic1 libevent-2.1-7"
```

### TL;DR

Prepare your Linux environment with this:
```
sudo apt update
sudo apt install curl
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
nvm install --lts
nvm use --lts
npx playwright install-deps
```


