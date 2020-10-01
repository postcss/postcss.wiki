[PostCSS 8](https://github.com/postcss/postcss/releases/tag/8.0.0) does not bring significant API changes for end-users. We dropped support for old Node.js versions, but API was not changed.

PostCSS 8 supports plugins from PostCSS 7. You just need to update `postcss` dependency and tool, which run `postcss` (like `postcss-loader` or `postcss-cli`). But some PostCSS runners didn’t publish a new version with PostCSS 8.

## Webpack

✅ Supports PostCSS 8

1. Update `postcss-loader` to >= 4.0.2.
2. Add `postcss` dependency to your project or update it to >= 8.1.

If you have `[CSS] is not a PostCSS plugin`, replace `require('postcss-plugin')` to `postcss-plugin: {}` in PostCSS config or wait [for this PR](https://github.com/webpack-contrib/postcss-loader/pull/489).

## CLI

✅ Supports PostCSS 8

1. Update `postcss-cli` to >= 8.0.
2. Add `postcss` dependency to your project.

## JS API

✅ Supports PostCSS 8

1. Just update `postcss` dependency.
2. If you have custom plugins you may want to update them to avoid warning. See [PostCSS 8.0 Migration Guide for Plugin Developers](https://evilmartians.com/chronicles/postcss-8-plugin-migration).

## Gulp

✅ Supports PostCSS 8

1. Update `gulp-postcss` to >= 9.0.
2. Add `postcss` dependency to your project.

## Grunt

✅ Supports PostCSS 8

1. Move to `@lodder/grunt-postcss` >= 3.0.
2. Add `postcss` dependency to your project.

## Gatsby

✅ Supports PostCSS 8

1. Update to `gatsby-plugin-postcss` >= 3.0.
2. Add `postcss` dependency to your project.


## Create React App

❌ **Support [this PR](https://github.com/facebook/create-react-app/pull/9716)** to get PostCSS 8 in CRA 4.0.

For now, you need to avoid using PostCSS 8 plugins.

## Next.js

❌ **Support [this issue](https://github.com/vercel/next.js/issues/17242)** to update PostCSS 8 in Next.js.

For now, you need to avoid using PostCSS 8 plugins.

## Nuxt.js

❌ **Support [this issue](https://github.com/nuxt/nuxt.js/issues/8087)** to get PostCSS 8 in Nuxt.js 2.0.

For now, you need to avoid using PostCSS 8 plugins.

## Rollup

❌ **Support [this PR](https://github.com/egoist/rollup-plugin-postcss/pull/325)** to update PostCSS 8 in Rollup.

For now, you need to avoid using PostCSS 8 plugins.

## Parcel

❌ **Support [this PR](https://github.com/parcel-bundler/parcel/pull/5166)** to get PostCSS 8 in Parcel 2.0.

For now, you need to avoid using PostCSS 8 plugins.