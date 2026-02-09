Our app is compatible with your phone, whether you are an Android or iOS user. Currently a build of our app can be installed by [creating a development build using Expo](https://docs.expo.dev/develop/development-builds/expo-go-to-dev-build/).

> [!CAUTION]
> This process should only be attempted by developers. Once a stable version is ready we aim to make it available on both the Google Play and App Stores and this process will not be necessary. Proceed at your own caution.

1. First clone the repository.
```sh
git clone https://github.com/PlaceholderGroup/app.git
```
2. Then `cd` to the root directory.
```sh
cd app
```
3. Install the dependencies.
```sh
npm ci
```
4. Finally follow the steps in [the Expo Development Build guide](https://docs.expo.dev/develop/development-builds/expo-go-to-dev-build/) to create and load a development build.