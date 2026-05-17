# example-percy-detox

Example app demonstrating Percy's [Detox](https://wix.github.io/Detox/) integration via [`@percy/detox`](https://github.com/percy/percy-detox).

A small React Native welcome → hello / world / goodbye app with `testID`s on every interactive element. Built from the stock `@react-native-community/cli init --version 0.74.5` scaffold with Detox wired up.

## Detox Tutorial

The tutorial assumes you're already familiar with React Native and
[Detox](https://wix.github.io/Detox/) and focuses on using it with Percy. You'll still
be able to follow along if you're not familiar with Detox, but we won't
spend time introducing Detox concepts.

The tutorial also assumes you have [Node 18+ with
npm](https://nodejs.org/en/download/),
[git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git), and one of:

- **Android:** JDK 17, Android SDK 34, and an Android emulator named `Pixel_7_API_34`.
- **iOS** (macOS only): Xcode 15+, CocoaPods, and an iOS Simulator (defaults to `iPhone 15`; override with `DETOX_IOS_DEVICE`).

### Step 1

Clone the example application and install dependencies:

```bash
$ git clone https://github.com/percy/example-percy-detox.git
$ cd example-percy-detox
$ npm install --legacy-peer-deps
```

Then build for your platform of choice:

```bash
# Android
$ npm run build:android

# iOS (macOS only — install CocoaPods first: `cd ios && pod install && cd ..`)
$ npm run build:ios
```

The example app and its tests will now be ready to go.

### Step 2

Sign in to Percy and create a new **App**-type project. After
you've created the project, you'll be shown a token environment variable that starts with `app_`.

### Step 3

In the shell window you're working in, export the token environment variable:

**Unix**

``` shell
$ export PERCY_TOKEN="<your token here>"
```

**Windows**

``` shell
$ set PERCY_TOKEN="<your token here>"

# PowerShell
$ $Env:PERCY_TOKEN="<your token here>"
```

Note: Usually this would only be set up in your CI environment, but to keep things simple we'll
configure it in your shell so that Percy is enabled in your local environment.

### Step 4

Check out a new branch for your work in this tutorial (we'll call this branch
`tutorial-example`), then run tests & take snapshots:

``` shell
$ git checkout -b tutorial-example

# Android
$ npx percy app:exec -- npm run test:android

# or iOS
$ npx percy app:exec -- npm run test:ios
```

This will run the app's Detox tests, which contain calls to create Percy snapshots. The snapshots
will then be uploaded to Percy for comparison. Percy will use the Percy token you used in **Step 2**
to know which organization and project to upload the snapshots to.

You can view the screenshots in Percy now if you want, but there will be no visual comparisons
yet. You'll see that Percy shows you that these snapshots come from your `tutorial-example` branch.

### Step 5

Use your text editor to edit `App.tsx` and introduce some visual changes. For example, you can
change the welcome text styling to bold. After the change, that line looks
like this:

``` tsx
<Text testID="welcome" style={{ fontSize: 24, fontWeight: 'bold' }}>Welcome</Text>
```

### Step 6

Commit the change:

``` shell
$ git commit -am "Bold welcome text"
```

### Step 7

Run the tests with snapshots again:

``` shell
$ npx percy app:exec -- npm run test:android   # or: npm run test:ios
```

This will run the tests again and take new snapshots of our modified application. The new snapshots
will be uploaded to Percy and compared with the previous snapshots, showing any visual diffs.

At the end of the test run output, you will see logs from Percy confirming that the snapshots were
successfully uploaded and giving you a direct URL to check out any visual diffs.

### Step 8

Visit your project in Percy and you'll see a new build with the visual comparisons between the two
runs. Click anywhere on the Build 2 row. You can see the original snapshots on the left, and the new
snapshots on the right.

Percy has highlighted what's changed visually in the app! Snapshots with the largest changes are
shown first You can click on the highlight to reveal the underlying screenshot.

If you scroll down, you'll see that no other test cases were impacted by our changes to the welcome
text. The unchanged snapshots appear grouped together at the bottom of the list.

### Finished! 😀

From here, you can try making your own changes to the app and tests, if you like. If you do, re-run
the tests and you'll see any visual changes reflected in Percy.
