# Changelog

## [1.0.3](https://github.com/sydgren/vite-plugin-laravel-translations/compare/vite-plugin-laravel-translations-v1.0.2...vite-plugin-laravel-translations-v1.0.3) (2026-12-10)


### Bug Fixes

* migrate to Vite's hotUpdate hook and update toolchain ([#7](https://github.com/sydgren/vite-plugin-laravel-translations/issues/7)) ([a450bb2](https://github.com/sydgren/vite-plugin-laravel-translations/commit/a450bb25f465f08364b44a5561a2e60a60bbb0c0))

## [1.0.2](https://github.com/sydgren/vite-plugin-laravel-translations/compare/vite-plugin-laravel-translations-v1.0.1...vite-plugin-laravel-translations-v1.0.2) (2026-09-17)


### Bug Fixes

* interpolation corruption, HMR path matching, and footprint ([#5](https://github.com/sydgren/vite-plugin-laravel-translations/issues/5)) ([aaef3dc](https://github.com/sydgren/vite-plugin-laravel-translations/commit/aaef3dc68ba60ea5eff8400316622726255c6bf3))

## [1.0.1](https://github.com/sydgren/vite-plugin-laravel-translations/compare/vite-plugin-laravel-translations-v1.0.0...vite-plugin-laravel-translations-v1.0.1) (2026-06-15)


### Bug Fixes

* read JSON translation files directly instead of via dynamic import ([#3](https://github.com/sydgren/vite-plugin-laravel-translations/issues/3)) ([1d27d4c](https://github.com/sydgren/vite-plugin-laravel-translations/commit/1d27d4c75efeb811b322d0c8743dd19dd355c733))

## Release v0.3.0 - Vite Env, Github Workflows & Updates

- Fixed issue with `mergeDeep` function when importing `.json` files using `pnpm`
- Updated project to use latest `NPM` packages
- Updated `eslint` and `prettier` configurations
- Updated package to use `vite` for `build` process
- Added new plugin variable `useGlobalVar` for backwards compatiblity
- Added `Github Actions` workflows for `CI/CD` pipeline builds
- Added `dependabot` configuration for staying updated
- Prepare for versioning with `semantic-release`

</br>

### Breaking Changes

- Switched `LARAVEL_TRANSLATIONS` to use `import.meta.env` as `VITE_LARAVEL_TRANSLATIONS`:

  ```js
  // app.js
  // 1. Create i18n instance with options
  const i18n = VueI18n.createI18n({
    locale: "ja", // set locale
    fallbackLocale: "en", // set fallback locale
    messages: import.meta.env.VITE_LARAVEL_TRANSLATIONS, // set locale messages
    // If you need to specify other options, you can set other options
    // ...
  });
  ```

  Please now use `import.meta.env.VITE_LARAVEL_TRANSLATIONS` instead of `LARAVEL_TRANSLATIONS` in your project or add the following to your `vite.config.ts`:

  ```js
  import laravelTranslations from 'vite-plugin-laravel-translations';

  export default defineConfig({
  	...
  	plugins: [
  		laravelTranslations({
  			// # Backwards compatibility for `LARAVEL_TRANSLATIONS`
  			useGlobalVar: true,
  		}),
  	],
  });
  ```
