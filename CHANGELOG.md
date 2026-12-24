# [7.5.0](https://github.com/iCHEF/gypcrete/compare/v7.4.0...v7.5.0) (2026-12-24)



# [7.4.0](https://github.com/iCHEF/gypcrete/compare/v7.3.0...v7.4.0) (2026-12-18)


### Bug Fixes

* **ci:** npm-install-with-cache-action@v4 需明確指定 engine: yarn ([b9f2b4e](https://github.com/iCHEF/gypcrete/commit/b9f2b4ed8b8cc8b0490c000f73fb2794454c18de))
* **ci:** 在 lint/test 前加 yarn prepublish 確保 lib/ 存在 ([f823066](https://github.com/iCHEF/gypcrete/commit/f823066fc70800723aa8d7d9ed8b4dfdd25ca76e))
* **storybook:** 為 Node v26 build 加上 --openssl-legacy-provider ([2bbee65](https://github.com/iCHEF/gypcrete/commit/2bbee650e1e08317fb0561c25c230aac0dae3227)), closes [storybookjs/storybook#19692](https://github.com/storybookjs/storybook/issues/19692)



# [7.3.0](https://github.com/iCHEF/gypcrete/compare/v7.2.0...v7.3.0) (2025-08-01)


### Bug Fixes

* correct cardProps declaration position in Card component ([2920446](https://github.com/iCHEF/gypcrete/commit/2920446f610d506ce1a86bdf6cf4cd57a93af818))
* update gap of card layout ([fff4453](https://github.com/iCHEF/gypcrete/commit/fff4453e63b57cd01cc5ef0da2fbae63d33b709c))


### Features

* add CardContainer component with styles and Storybook examples ([e1865f4](https://github.com/iCHEF/gypcrete/commit/e1865f40b88aab9c258c653a317d26f8efa743e1))
* add cardLayoutProps to CardLayout for passing additional attributes ([123ed3f](https://github.com/iCHEF/gypcrete/commit/123ed3f010f82062e5bc37c0be3779c675434fdc))
* add new SVG icons for Card component ([7e94bfa](https://github.com/iCHEF/gypcrete/commit/7e94bfa00dbc3eae87b2ed8ab87248f6f0c5bf24))
* generate various Icon components from svg ([4b83ac7](https://github.com/iCHEF/gypcrete/commit/4b83ac75e537dd585fc05f717168a81be863c14a))
* implement Card component with styles and tests ([3e31ce6](https://github.com/iCHEF/gypcrete/commit/3e31ce68f99589c5e36ee4e34e88bb14e8af85b3))



# [7.2.0](https://github.com/iCHEF/gypcrete/compare/v7.1.0...v7.2.0) (2025-05-16)


### Bug Fixes

* add ignore stylelint command ([596e46f](https://github.com/iCHEF/gypcrete/commit/596e46f305098490bbbc381707203db6f6f3830a))


### Features

* add Visibility icon component ([2442693](https://github.com/iCHEF/gypcrete/commit/2442693c2ae1e760c4f3334fcf10dc4d962b8527))



# [7.1.0](https://github.com/iCHEF/gypcrete/compare/v7.0.1...v7.1.0) (2024-04-12)

### Bug Fixes

- pass down disabled prop in the rowComp Hoc ([723ba8b](https://github.com/iCHEF/gypcrete/commit/723ba8b31d1b7d0c7d901b2466a364b2a3616a76))

### Features

- remove opacity style of disabled html attribute ([c96eb64](https://github.com/iCHEF/gypcrete/commit/c96eb64447514efc79bcd0a33e9a3729fc854de3))

## [7.0.1](https://github.com/iCHEF/gypcrete/compare/v7.0.0...v7.0.1) (2024-02-02)

### Features

- integrate storybook with chromatic ([dd911b8](https://github.com/iCHEF/gypcrete/commit/dd911b82ea31f4e1d1534574d2f70f19ac551c96))

# [7.0.0](https://github.com/iCHEF/gypcrete/compare/v6.1.0...v7.0.0) (2024-01-26)

### Bug Fixes

- Fix warning message in SelectRow.js ([26f200f](https://github.com/iCHEF/gypcrete/commit/26f200f8fab14f3bb67dedb69a2deb44eee00749))

### Features

- upgrade react to v18 ([f6366f4](https://github.com/iCHEF/gypcrete/commit/f6366f452ccde2955931984a556bc3637b56bb7a))

# [6.1.0](https://github.com/iCHEF/gypcrete/compare/v6.0.0...v6.1.0) (2023-09-15)

### Features

- add 'upload' icon ([380c79c](https://github.com/iCHEF/gypcrete/commit/380c79c70a03b37b4c1725015e8fb3fa5ccae971))
- add zIndex prop to renderToLayer hoc ([8dc8de2](https://github.com/iCHEF/gypcrete/commit/8dc8de2dccd46618eb8456fad0a55f819afc9ec1))

# [6.0.0](https://github.com/iCHEF/gypcrete/compare/v5.3.0...v6.0.0) (2023-06-27)

### Features

- replace create-react-context with the native React Context API ([39b825c](https://github.com/iCHEF/gypcrete/commit/39b825ccf92f6ad3073841285931b516fffa3dc8))
- upgrade react-textarea-autosize ([58ac7b7](https://github.com/iCHEF/gypcrete/commit/58ac7b762606bc72ff71a2cf03394a11821e35fe))

# [5.3.0](https://github.com/iCHEF/gypcrete/compare/v5.2.0...v5.3.0) (2023-03-10)

### Bug Fixes

- fix export ([399e9c6](https://github.com/iCHEF/gypcrete/commit/399e9c62dac933dad9a83a3dd6350983183df798))

### Features

- add getCroppingRect method on image editor ([a33b299](https://github.com/iCHEF/gypcrete/commit/a33b2995e06c11f20aeba901911815f17602424b))
- export getScaleFromCropRect ([c76b03a](https://github.com/iCHEF/gypcrete/commit/c76b03a86dd16e5ea397c04c034eddfe301654a4))

# [5.2.0](https://github.com/iCHEF/gypcrete/compare/v5.1.0...v5.2.0) (2022-11-04)

### Bug Fixes

- dont compute maxHeight of popover on horizontal placement ([581fc6c](https://github.com/iCHEF/gypcrete/commit/581fc6cfc7ca5f6b1bc4b170556e26d8839a4afc))
- offset is different from client rect ([15709f4](https://github.com/iCHEF/gypcrete/commit/15709f480ae05efd2f02c7a365709abb82b04f12))
- omit defaultPlacement ([25447fd](https://github.com/iCHEF/gypcrete/commit/25447fd118f9ddc3a1313bac13b4f65ff57851c8))
- should not consider another side arrow position ([c8350f1](https://github.com/iCHEF/gypcrete/commit/c8350f127bf6c2b50b00da8a2893ab467cca1515))

### Features

- add left placement strategies ([04cdd75](https://github.com/iCHEF/gypcrete/commit/04cdd75e953d30d1dfff609bf2d8af80c4aa8292))
- add right / left placement style ([0c70168](https://github.com/iCHEF/gypcrete/commit/0c70168355567b0f5638ce5d6dd9f63fd6429ebb))
- add right placement strategy ([80a851f](https://github.com/iCHEF/gypcrete/commit/80a851f4276a45ea9663438127a07a4a368a6763))
- add top and bottom placement strategy ([deadab0](https://github.com/iCHEF/gypcrete/commit/deadab04f3cec936a5c3c410d368370a0eef31d0))
- make arrowPosition consider top and left ([0998cce](https://github.com/iCHEF/gypcrete/commit/0998cce139064b63aba15821788c7cb336da12bb))
- make defaultPlacement changeable for anchored component ([5e84517](https://github.com/iCHEF/gypcrete/commit/5e84517c7c77c84866013930289f06ceef63c8b7))
- move getPosition logic into placement strategy ([51f4d62](https://github.com/iCHEF/gypcrete/commit/51f4d623c5a78377f196953f9d5d2eed409adbf9))
- simplify logic ([ff78d60](https://github.com/iCHEF/gypcrete/commit/ff78d60cfda3693898d22e4ecb9a578ea3158ce8))

# [5.1.0](https://github.com/iCHEF/gypcrete/compare/v5.0.1...v5.1.0) (2022-10-21)

### Features

- add test case ([2c3e460](https://github.com/iCHEF/gypcrete/commit/2c3e4605c00599fe1d730e81c08f9d4ab0ba5ee3))

## [5.0.1](https://github.com/iCHEF/gypcrete/compare/v5.0.0...v5.0.1) (2022-05-26)

### Features

- add `release-drafter.yml` ([64195e5](https://github.com/iCHEF/gypcrete/commit/64195e5131784313dd78e8c8e1ad545ac1b912de))
- upgrade auto assign workflow ([faa0ab4](https://github.com/iCHEF/gypcrete/commit/faa0ab4fe7752aeb3ea14b4d33d15e8bc4fa8cce))

# [5.0.0](https://github.com/iCHEF/gypcrete/compare/v4.4.0...v5.0.0) (2022-05-13)

### Bug Fixes

- CI never stop running caused by watch mode ([2da930d](https://github.com/iCHEF/gypcrete/commit/2da930dba2dc161058e3c63bca8fdd1dfb36b6d6))
- clean code ([d54c000](https://github.com/iCHEF/gypcrete/commit/d54c0009d00b4c2039e11cbe3225d1345998b602))
- fix code review ([830c305](https://github.com/iCHEF/gypcrete/commit/830c305aeed1d2735b49f11124a98f49b0ee5323))
- fix props name ([53f3719](https://github.com/iCHEF/gypcrete/commit/53f3719c978a3fae446fa7afd2c6059ae00e1c2b))
- fix scss file indentation ([176bc6f](https://github.com/iCHEF/gypcrete/commit/176bc6f2f8dfc79521da05fc88b233d77b3c7829))
- lint error ([e1b1bb1](https://github.com/iCHEF/gypcrete/commit/e1b1bb1e0b01af42ba12064351f711b50aeb95bc))
- lint error ([1262b03](https://github.com/iCHEF/gypcrete/commit/1262b032f8acf603a2ca1ce7969ee55cd0ab0f1d))
- lint issue ([488503d](https://github.com/iCHEF/gypcrete/commit/488503d45ce3f5e1c34400bc2598c9d68f6d04a4))
- linter errors in Radio.scss ([9cf2722](https://github.com/iCHEF/gypcrete/commit/9cf27220d69aa60737c3501823561e9d23c53e70))
- **package.json:** fix generate-icon-components script ([7b95c83](https://github.com/iCHEF/gypcrete/commit/7b95c8343ae7309ae1037029e19be46c993c6099))
- remove build job ([94dbe0d](https://github.com/iCHEF/gypcrete/commit/94dbe0d64695e457b86f76c465fa73ba6f057c8c))
- scss stylelint errors ([ff68819](https://github.com/iCHEF/gypcrete/commit/ff688194a0f201660cfc8804adda03474be1e4c9))
- should not asideControlClickableOnDisabled if not disabled ([673ad51](https://github.com/iCHEF/gypcrete/commit/673ad5168617d7f16bd58de6ce136dca1550a588))

### Features

- add .nvmrc for node version ([4c0a1b9](https://github.com/iCHEF/gypcrete/commit/4c0a1b9c28dc1249fec1c5a5fd5aa27df9bf95c7))
- add "conventional-changelog-cli to package.json ([ad22c1f](https://github.com/iCHEF/gypcrete/commit/ad22c1f6d5d7c3138c6bbd8e2a2ca6e74b53585c))
- add `add-location` icon ([39aa011](https://github.com/iCHEF/gypcrete/commit/39aa011f88d55aa26b5a9bfd79ebfdc6f5e1d23a))
- add canary release workflow ([fa17c3d](https://github.com/iCHEF/gypcrete/commit/fa17c3db8a413e3d73b429e7cf5159fc2246d72f))
- add ci workflow with codecov ([5f56f15](https://github.com/iCHEF/gypcrete/commit/5f56f15384e0ec0d01d96bb55aa71fa4b80eed7d))
- add Location icon ([d7a5cc3](https://github.com/iCHEF/gypcrete/commit/d7a5cc33f6be93c293ca0c0fe7eb324d7caadea9))
- add props for RadioSelectList ([984dedc](https://github.com/iCHEF/gypcrete/commit/984dedccdd7a0655de582ccde184000b5c94fd02))
- add radio-empty.svg and radio-selected.svg ([ad75ef6](https://github.com/iCHEF/gypcrete/commit/ad75ef6e0a11195899a657a5e9d35bba39ce827c))
- add release workflow ([6620403](https://github.com/iCHEF/gypcrete/commit/66204034d4a1ea59a3d73d26721c609b6b4362aa))
- add SvgRadioEmpty and SvgRadioSelected ([cdfb6d4](https://github.com/iCHEF/gypcrete/commit/cdfb6d4f4b269748675788f40f7780d2710f6911))
- change `fill` value to currentColor ([b2e51ca](https://github.com/iCHEF/gypcrete/commit/b2e51ca1bbe82801a1ee510ee9a746e97f810e23))
- change AddLocation icon ([8ad1d7b](https://github.com/iCHEF/gypcrete/commit/8ad1d7b18587622ce8ccedf1c4f11a697c882c34))
- change Location icon ([ad2600b](https://github.com/iCHEF/gypcrete/commit/ad2600b299f7f482b3ef96a951145369e6a01a79))
- **CheckboxEmpty:** rename radio-empty with checkbox-empty ([369a6b3](https://github.com/iCHEF/gypcrete/commit/369a6b387f9fcee626221813a16acf83277f741e))
- **CheckboxHalf:** rename to CheckboxHalf ([33cf1da](https://github.com/iCHEF/gypcrete/commit/33cf1da858fd6a78a76c22714012c011ecfafe0a))
- **CheckboxSelected:** rename to CheckboxSelected ([0883c8d](https://github.com/iCHEF/gypcrete/commit/0883c8da39c77caee12ec2aa6857e4a725f6f5d6))
- deleted unused deploy.sh ([c06773e](https://github.com/iCHEF/gypcrete/commit/c06773e407832ecddc50cdb12ff434b7ee0c051b))
- deleted unused travis cd ([c4a99b1](https://github.com/iCHEF/gypcrete/commit/c4a99b1ab8e39c9f6a5dd1d9149e488f1a03e03f))
- export RadioSelectList and RadioSelectOption ([825d0b1](https://github.com/iCHEF/gypcrete/commit/825d0b1f8ad826ebb972929b62a55524e1b365c0))
- implement Radio component ([df4e347](https://github.com/iCHEF/gypcrete/commit/df4e347d603802fe1fb8ab6132e5928b02619424))
- implement RadioSelectList and RadioSelectOption ([d595eaf](https://github.com/iCHEF/gypcrete/commit/d595eafc16ad41a435a5970fdd6df1956ff8eb71))
- remove fixed `fill` color ([87ba9ce](https://github.com/iCHEF/gypcrete/commit/87ba9cedef64c83897925cf9f7901ffe4b336344))
- specify node maximum version in package.json ([86aee36](https://github.com/iCHEF/gypcrete/commit/86aee360d2b1daf171722a93c7277129b25db4bb))
- update release workflow ([00fba6d](https://github.com/iCHEF/gypcrete/commit/00fba6d9741fb8b6fb90e38ba90f924a3481a69e))
- update release workflow with `iCHEF/npm-install-with-cache-action@v1` ([40cfe3a](https://github.com/iCHEF/gypcrete/commit/40cfe3ad3f04b2eb00215235f9447c1838be297d))
- use ichef npm-install-with-cache-action to install packages ([3ff5ed1](https://github.com/iCHEF/gypcrete/commit/3ff5ed136f5f5c73fde14cbb545b5be5725c9bfa))

# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased]

### Changed

- [Core] Should not apply asideControlClickableOnDisabled if not disabled. (#332)

### Added

- [Core] Add new icon: Location. (#333)
- [Core] Add Radio component (#338, #339)
- [Form] Add RadioSelectList and RadioSelectOption (#340)

### Breaking

- [Core] Rename radio-empty.svg to checkbox-empty.svg (#337)
- [Core] Rename radio-half.svg to checkbox-half.svg (#337)
- [Core] Rename radio-selected.svg to checkbox-selected.svg (#337)
- [Core] Fix the svgr/cli version at v5.5.0(#347)

## [4.4.0]

### Breaking

- [Core] Remove deprecated behavior in Popup, which will treat element of `buttons` as props to `<PopupButton>`, if `element.type` is not `<PopupButton>`. (#276)
- [Core] `<Popup>` is revised to match latest design spec: (#293)
  - no longer supports horizontal buttons.
  - ~takes a `{ title, desc }` object format for `message` prop.~
  - supports optional `title` prop. (from #300, dropping change from prev line.)
  - uses `size` prop instead of `large` boolean prop.
  - drops the following props: `customMessageNode`, `messageTitle`, `messageDesc`, `buttonsDirection`.

### Changed

- [Core] when message prop of `<Popup>` is a string, pass it to `<PopupMessage>` as `title` prop. (#279)
- [Core] Change `<Icon>` implementaion from icon-font to inline-svg. (#280)
- [Core] Upgrade `eslint-config-ichef` packages to `v8.0.0`. (#290)
- [Core] Use node 12 in travis CI. (#290)
- [Core] Add `titleRightArea` on `<Section>` / `<List>`. (#297)
- [Core] Fix popover placement when there is no enough space on top or bottom of content. (#303)
- [Core] Change `<EditableTextLabel>` onTouchStart event handler to onTouchEnd event handler (#310)
- [Core] Disable dropdown icon when `<SelectRow>` is ineditable. (#320)
- [Core] Add `skip` prop on `closable` mixin. (#324)
- [Core] Add `refreshOnWindowResize` and `distanceFromAnchor` prop on `anchored`. (#324)
- [Core] Add `postfix` prop on `<TextInput>` / `<TextInputRow>`. (#327)
- [Core] Remove css property. (#329)

### Added

- [Core] Add `muted` prop on following component: (#278)
  - `<Button>`
  - `<Checkbox>`
  - `<SearchInput>`
  - `<Switch>`
  - `<TextInput>`
  - `<TextLabel>`
  - `<ListRow>`
- [Core] Add new icons: `takeout` (#283), `more` (#287), `table` & `order-sheet` (#323).
- [Core] Add `topArea` prop to `<List>`. (#311)
- [Core] Add `people` in `<Icon>`. (#313)
- [Core] Add `asideClickableOnDisabled` prop to `<RowComp>`. (#325)

## [4.3.0]

### Added

- [Core] Allow passing remaining props to wrapper DOM element. (#267, #269)
- [Core] Add props for default popup UI layout and update tests. (#271)

### Changed

- [Core] Reduce icon font to only WOFF and WOFF2 formats. (#266)
- [Core] Add sort icon. (#268)
- [Core] Add announce icon. (#272)
- [Core] Add `large` prop to `<Popup>`. (#273)
- [Core] Add `messageTitle` and `messageDesc` prop to `<Popup>`.

## [4.2.1]

### Changed

- [Core] Fix that we have to click twice to close gyp-closable after click in wrapped component. (#262)
- [Build] Fix deploy script to push back converted tags; bump minor for canary builds. (#261)

## [4.2.0]

### Changed

- [Core] Update `<ListRow>` & `<List>` styles for supporting nested list better. (#257)
- [Core] Fix `rowProps` used to be replaced in mixin `formRow`.(#258)

## [4.1.0]

### Upgrade

- [Storybook] Upgrade `@storybook` packages to `v5.3.2`.

### Added

- [Storybook] Add and configure storybook docs addon.
- Add GitHub Action to auto assign reviews and assignee on PR opened and base on develop. (#243)
- [Core] Add new icon `mapping`. (#241)

### Changed

- [Storybook] Revamp all storybook docs with new `addon-docs`. (#239, #246 - #249, #251 - #253)
- [Core] Update `<List>`, `<Section>` to support `titleSize` option. (#242)
- [Storybook] Update `getPropTables.js` to fix prop table on doc page. (#244)
- [Storybook] Modify icon set source of `Basic icons set` page from `configs/fontello.config.json`. (#241)
- [Storybook] Fix Icon props doc page. (#241)
- [Core] Fix centered modal width. (#254)
- [Core] Fix anchored popover top position when document is scrollable. (#250)

## [4.0.0]

### Breaking

- [Core] [Form] [ImageEditor] Peer dependency changes:
  - Change from `@babel/runtime-corejs2` to `@babel/runtime-corejs3`.
- [Core] [Form] [ImageEditor] now exports CommonJS modules via "main" and ES modules via "module" field in `package.json`.
- [Core] `<ColumnView>`:
  - The `bottomPadding` prop is removed. Please use `bodyPadding` prop and pass an object instead.
- [Core] `<Modal>`:
  - `<Modal>` is refactored to render a `<ColumnView>` as its inner layout.
  - `<Modal>` no longer takes `size` and `bodyClassName` props.
  - The `bodyPadding` prop now takes an object and is passed to `<ColumnView>`.
- [Form] `<SelectList>`:
  - Rename prop `values` to `value`, and it receive a single value directly when is not `multiple`, and receive an array when `multiple` is true.
  - Rename prop `defaultValues` to `defaultValue`, and it receive a single value directly when is not `multiple`, and receive an array when `multiple` is true.
  - Rename prop `allOptionLabel` to `checkAllLabel`.
- [Form] `<SelectRow>`:
  - Rename prop `values` to `value`, and it receive a single value directly when is not `multiple`, and receive an array when `multiple` is true.
  - Rename prop `defaultValues` to `defaultValue`, and it receive a single value directly when is not `multiple`, and receive an array when `multiple` is true.
  - Rename prop `asideAll` to `asideAllLabel`.
  - Rename prop `asideNone` to `asideNoneLabel`.
- [ImageEditor] The instance method `getImageCanvas()` of `<ImageEditor>` now returns a `<canvas>` in the same dimension as the editor itself by default.

### Added

- [Core] [Form] [ImageEditor] setup `warning@4.0.3`.
- [Core] Add the `inline-info` icon to the selections of `<Icon>`.
- [Core] Add `flexBody` prop for `<ColumnView>` (and also `<Modal>`) to render its body as a Flexbox.

### Changed

- [Core] Update `<Section>` title style and increase bottom margin.
- [Core] Remove the only test cases that uses `sinon`; remove `sinon` from dev dependencies.
- [Form] Update `<SelectRow>` and `<SwitchRow>` to adpat vertically-reversed appearance as `<TextInputRow>` in v3.0.
- [Form] Add `desc` prop to `<SelectOption>`
- [form] `<SelectRow>` now considers empty string `''` as unset.
- [Storybook] Update examples for refactord `<ColumnView>` and `<Modal>`.

### Upgrades

- [Build] Upgrade to Babel v7.4.4 + `core-js` v3 to provide better polyfilling.
- [Build] Upgrade to Lerna v3.16.4; changes publish steps.
- [Build] Upgrade to `node-sass@4.12.0` for Node v10+ support.
- [Build] Upgrade to `stylelint@^10.0`, `autoprefixer@^9.6` and `postcss-loader@^3` for better CSS support.
- [Build] Upgrade other dev dependencies to address security alerts.

## [3.0.0]

### Breaking

- [Core] Add `verticalOrder` prop to `<Text>` so you can swap the position of `basic` and `aside`. Also applied to `rowComp()` mixin.
- [Core] Rewrite `<TextInput>` to match latest design, offering single-line `<input>`, multi-line `<textarea>` and supports custom rendering via render prop.
- [Form] `<TextInputRow>` now renders the new `<TextInput>` and forwards almost every prop to it, **without** a ref to its inner input.
- [Core] Add `<Avatar>` to display an image.

### Changed

- [ImageEditor] Add new instance method `getImageCanvas()` to get current image canvas element.
- [ImageEditor] Add new props `scale` & `onScaleChange` to make scale value of editor can be controlled.
- [Core] Refactored `closable()` mixin to detect inside/outside clicks via React SyntheticEvent mechanism instead of listening native events from DOM.
- [Storybook] Fix mangled component name in storybook build. (#203)
- [Storybook] Update examples for core `<TextInput>` and form `<TextInputRow>`. (#203)
- [Core] Change `rowComp()` to allow the appearance of `<Avatar>` alongside the text. (#208)
- [Core] Change `<Checkbox>` to display `<Avatar>`. (#208)
- [Form] Change `<SelectRow>` and `<Checkbox>` to display `<Avatar>`. (#208)
- [Storybook] Add examples for `<Avatar>` and the list components with `<Avatar>`s. (#208)

## [2.1.0]

### Changed

- [Core] Change `<SearchInput>` behavior:
  - Can be controlled now, via props `value`, `onChange` and `onReset`.
  - No longer trigger `onSearch` when input blur by default. You can enable this behavior by setting prop `searchOnInputBlur` be `true`
  - New prop `searchOnInputChange`, when it is `true`, `onSearch` will be triggered every time after input changed. The default value is `false`.
  - New prop `blockDuplicateValueSearch`, when it is `true`, `onSearch` will not be triggerd if input value is same with last time searching.
  - New prop `blockEmptyValueSearch`, when it is `true`, `onSearch` will not be triggerd if input value is empty.
  - Rename prop `input` to be `inputProps`.
- [Core] update `<SearchInput>` styles.
- [Core] Add centered prop into Modal to make it on top of screen by default (#196)
- [Core] Shorten width for multiple modal. (#197)
- [Core] Adjust padding-bottom of modal and column view. (#198)

## [2.0.1]

### Changed

- [Core] Fix `closable()` mixin to or not to call `onClose()` correctly on inside-clicks. (#193)

## [2.0.0]

### Breaking

- [Core] [Form] [ImageEditor] Peer dependency changes:
  - Switch from `babel-runtime` to `@babel/runtime-corejs2`. (#185)
  - Upgrade to `react@^16.6.0` and `react-dom@^16.6.0`. (#187)
- [Core] `anchored()` HOC mixin no longer uses `ReactDOM.findDOMNode()` to find the actual node for you. You should now manually set ref to both _anchor_ element and _wrappred_ element instead. Please read #189 for more info.

### Changed

- [Core] Remove flow type annotation. (#180)
- [Core] Adapt React Portal in `renderToLayer()` HOC mixin. (#188)
- [Core] Refactor `anchored()` mixin to extrac its positioning logic, and adapt memoize approach to not rely on lifecycle methods. (#190)
- [Core] Refacto `closable()` mixin to reduce useless render calls. (#192)
- [Storybook] Upgrade to `@storybook/react@^4.0.0` to support Babel 7. (#187)
- [Build] Upgrade to `enzyme@3.7.0`; fix tests for that. (#183)
- [Build] Upgrade to Babel v7; switch to project-scope Babel config. (#185)
- [Build] Upgrade to `jest@23.6.0` to support Babel 7. (#185)
- [Build] Upgrade to `eslint@5.8.0`, `eslint-config-ichef@2.0.1` and `eslint-config-airbnb@17.1.0`. (#186)
- [Build] Upgrade to `react@16.6.1` and `prop-types@15.6.2`. (#187)

## [1.10.0]

### Added

- [Core] Add new `<SplitView>` and `<SplitViewColumn>`. (#178)
- [Storybook] Add examples for `<SplitView>` and its usage with `<ColumView>`. (#178)

### Changed

- [Core] `closable()` mixin is now triggered on `touchend` events on touch devices. (#176)
- [Core] Update `<ColumnView>` layout styles; allow overriding bottom padding. (#178)
- [Storybook] Update examples for `<Popover>` to add a row of hyperlink `<Button>`. (#176)
- [Storybook] Split stories into different package-based sections. (#177)

## [1.9.0]

### Added

- [Core] Add new `<Section>` as a general content wrapper with optional title and description text. (#166)
- [Form] Add the `showCheckAll` prop to disable `checkAll` option in `<SelectList>`. (#170)
- [Form] Let `<SelectList>` accept the `title` and `desc` props. (#171)

### Changed

- [Core] Update `<List>` to wrap its own body with `<Section>`. (#166)
- ~~[Core] Update `<ListRow>` to remove vertical margin from nested `<List>`. (#166)~~
- [Core] Remove vertical margin from `<List>` by context when placed inside `<ListRow>` or `<Popover>`. (#169)
- [Storybook] Add examples for `<Section>`. (#166)
- [Core] Removed padding in `<ColumnView>` body. (#167)
- [Core] `<HeaderRow>` can now disable an area by setting `false` to it. Styles updated. (#167)
- [Core] Update colors for `<ListRow>`. Add v3 color plates. (#172)
- [Storybook] Upgrade `@storybook/react` and its addons to `3.4.11`. (#173)

### Fixed

- [Core] Fix `anchored()` mixin horizontal alignment when anchor is larger than component applying the mixin. (#168)
- [Storybook] Fix prop tables for each component. (#173)

## [1.8.1]

### Added

- [Form] Add new `SelectOption.typeSymbol` for element type comparison. (#157)
- [Form] Add `getElementTypeSymbol` helper for getting type symbol from React Element. (#157)

### Changed

- [Core] Update styles to match design for: `<List>`. (#159)
- [Core] `<Button>`s are now `bold` by default. (#159)
- [Core] The following components now preserve white spaces: (#160)
  - `<Text>` (which is in most row-components)
  - `<List>` (in title and desc)
  - `<ListRow>` (in desc)
  - `<Tag>`
  - `<Tooltip>`
- [Core] Input inside `<EditableBasicRow>` does not blur on component status change anymore. (#161)
- [Build] Update deploy steps. (#164)

### Fixed

- [Form] Fix Popover inside `<SelectRow>` should not auto-close under multiple selection mode. (#158)
- [Core] Fix `<ListRow>` footer should not render empty `<p>` tags. (#159)
- [Core] Fix the bug that the bottom border of the title in the normal `<List>` lacks a right margin. (#163)

## [1.8.0]

### Added

- [ImageEditor] Add new package `@ichef/gypcrete-imageeditor`. (#148, #149, #150, #151)
  This new component supports:
  - Creating a cropping rectangle from an image in given dimension
  - Adjust image scaling with a slider
  - Customizable scaling range
  - Display a placeholder when image isn't specified
  - Display a loading animation when `loading` is set
- [Storybook] Add examples for `<ImageEditor>`. (#150)
- [Form] New `multiLine` mode for `<TextInputRow>`. It renders a `<textarea>` instead,and auto-grows as user types. (#155)
- [Storybook] Add examples for multi-line usage of `<TextInputRow>`. (#155)

### Changed

- Refactor to reuse shared webpack configs between packages. (#148)
- Allow React 16.x as peer dependency. (#153)

### Fixed

- [Core] Fix some content might exceed `<Popover>` container. (#147)
- [Form] Fix `<Popover>` inside `<SelectRow>` should not be closed until user clicks on the checkbox. (#147)

## [1.7.2]

### Fixed

- [Core] Add a function to close the `<Modal>` when users click `<Overlay>` and the onClose prop exists. (#140)

### Changed

- [Core] Update styles for `<ListRow>` to match design in nested lists. (#141)
- [Core] Update `<Button>` to support rendering into custom HTML tags. (#144)
- [Storybook] Add the showcase of two overlaying `<Modal>`. (#140)
- [Storybook] Add examples for nested `<List>`. (#141)

## [1.7.1]

### Fixed

- [Core] Fix `<Modal>` not rendering its content (#139)
- [Core] Remove the `Closable` HOC from `<Modal>` to prevent unexpected closing behaviors occur when more than one modals are open. (#139)

### Changed

- [Storybook] Refine the showcase of `<Modal>` component. (#139)

## [1.7.0]

### Added

- [Core] Migrate `<Modal>` from ic-framework-react and ic-framework. (#137)

### Changed

- [Core] `<HeaderRow>` now accepts `children` and renders. (#136)
- [Form] `<SelectOption>` now accepts and passes unknown props to its inner `<Checkbox>`. (#136)

## [1.6.0]

### Added

- [Core] Add new `<PopupButton>` which renders a pre-configured `<Button>` that should be used inside a `<Popup>`. (#127)
- [Core] Add `buttonsDirection` prop to `<Popup>` to align its buttons either vertically (as default) or horizontally. (#127)

### Changed

- [Core] Update styles for `<Popup>` to better match design. (#127)
- [Core] Refactor `<Popup>` to simplify codes. (#127)
- [Storybook] Update examples for `<Popup>`. (#127)
- [Core] Remove `z-index` from components with `renderToLayer()` HOC mixin. They will now be stack based on the stacking context on the base layers. (#128)
- [Storybook] Fix the showcase of `<Tooltip>` component. (#129)
- [Core] Change aside label of `<Text>` to inherit parent color but with 70% opacity. (#131)
- [Storybook] Update examples for `<Button>` (#131)
- Fix CI not aware of failing tests with `--bail` workaround. (#132)
- Upgrade dependency packages. (#133)

### Minor Breaking

- [Core] `<Popup>` is no longer wrapped with `closable()` mixin, will not respond to ESC key now. (#127)
- [Core] Default color for `<Button>` is now black. (#131)
- [Core] Remove `primary` prop from `<Button>` in favor of cross-component `bold` prop on `rowComp()`. (#131)

## [1.5.2]

### Changed

- [Form] The popover inside a single-value `<SelectRow>` should now close automatically after click on any option. (#125)
- [Form] Update examples for `<SelectRow>`. (#125)

### Fixed

- [Core] Fix `<Popover>` should only scroll its container. (#125)

## [1.5.1]

### Changed

- [Form] Update `<SelectRow>` to use new `dropdown` icon. (#124)

### Fixed

- [Core] Fix `<Checkbox>` not displaying correct icons. (#124)

## [1.5.0]

### Added

- [Core] Added 7 new icons: (#121)
  - dropdown
  - remove-element
  - inline-question
  - first-page
  - prev-page
  - next-page
  - last-page

### Changed

- [Core] `closable()` HOC mixin now takes runtime options via props. (#118)
- [Form] `formRow()` HOC mixin now takes `withRef` option to maintain a ref to its wrapped component. (#118)
- [Form] `<TextInputRow>` and `<SwitchRow>` now accepts `children` prop, will render inside `<ListRow>`. (#118)
- [Form] `<TextInputRow>` now exposes ref to inner `<input>` via `getInputNode()` method. (#118)
- [Core] Updated 3 icons: (#121)
  - radio-empty
  - radio-half
  - radio-selected

### Fixed

- [Core] Fix classNames injected by `<IconButton>` will be overridden with custom `className`. (#117)
- [Core] Fix `<Popover>` should have `max-height` while making its content scrollable. (#120)
- [Form] Fix unset `<SelectRow>` showing 'All' when it has no option. (#120)
- [Form] Fix unset `<SelectRow>` label should be tinted. (#120)
- [Form] Fix a non-multiple `<SelectRow>` with only one `<Option>` showing **All** when the only option is checked. (#122)

## [1.4.0]

### Added

- [Form] Add transition to text in `<TextInputRow>` when being focused.
- [Core] Add `tinted` prop for `<IconButton>` for a half-transparent icon.

### Changed

- [Form] `<SelectList>` now passes sorted values via `onChange()`
- [Form] `<SelectRow>` now caches values internally, and use that to control `<SelectList>`
- [Form] Customize display labels for `<SelectRow>` with `asideAll`, `asideNone` and `asideSeparator`.
- [Form] Extract `parseSelectOptions()` helper to read from children of `<SelectOption>`s.
- [Core] `<ListRow>` stops forwarding status props to children via context. This is changed against `v1.2.0`.

### Fixed

- [Form] Fix input inside `<TextInputRow>` should take up whole space.
- [Form] Fix input inside `<TextInputRow>` should not have background.
- [Core] Fix click events are ignored if fire from components inside `closable()` HOC mixin configured to close on inside click.

## [1.3.2]

### Fixed

- Fix `@ichef/gypcrete` not publishing anything. (#110)

## [1.3.2]

### Fixed

- Fixed CSS bundle requesting font files from broken path. (#108)

## [1.3.1]

### Changed

- Upgrade webpack to v3 (#101)
- [Core] Fix aside label for `<Text>` should turn white inside a highlighted `<ListRow>`. (#104)
- [Core] Adds hover background for `<ListRow>`. (#104)
- [Core] Fix vertical padding for `<HeaderRow>`. (#104)
- [Form] Add `<SelectRow>` which lets user to pick options from a `<SelectList>` rendered inside a `<Popover>`. (#107)

## [1.3.0]

### Added

- Migrate and refactor `<Popover>`, exporting an anchored one by default.
- Add new `closable()` HOC mixin to determine when to “close” on Esc key or on any key/touch on document.
- Add new `<SelectList>` to handle single or multiple selects by rendering a check list.
- Add new `<SelectOption>` to provide options for `<SelectList>`.

### Changed

- Gypcrete is now a multi-package mono-repo built on Lerna.
  It's currently split into:
  - **core** (publishes to `@ichef/gypcrete`)
  - **storybook** (publishes to gh-pages of this repository)
    But this should not affect the existing package, as the codes are untouched with this change. Please refers to README for details.
- Upgrade storybook libraries to v3.2.12, also fix the API changes of `storybook-addon-info`. (#93)(#95)
- Deprecate `escapable()` mixin in favor of new `closable()`.
- The `padding` option for `anchored()` is renamed to `edgePadding` for better understanding.
- Upgrade webpack of main package to v3. (#101)
- Upgrade jest to v21.2. (#103)

### Bugs Fix

- [InfiniteScroll] Attach scroll listener when the `scrollNode` is existing.
- [storybook] Fix <InfiniteScroll> stories.

### Breaking

- `<Tooltip>` now default-exports an anchored version. `<AnchoredTooltip>` is removed from bundle.

## [1.2.0]

### Breaking changes

- `<EditableBasicRow>` now passes all unknown props to its underlying input.

### Style changes

- Fix `<body>` to use `system-ui` font family.
- `<List>` title is now bold.
- `<ListRow>` now has 4px padding vertically and the same 16px horizontally.
- Minimal height for a row component is removed, while the minimal row height is maintained at 48px by:
  - 32px minimal height for visual element
  - 4px + 4px vertical padding of `<rowComp(Component)>`
  - 4px + 4px vertical padding of `<ListRow>`

### Component changes

- `<EditableTextLabel>` filters out `status` from its inner `<TextLabel>` when it's in edit mode.
- `<Text>` adds a `bold` prop to render its _basic text_ in bolder font.
- `<ListRow>` now has its own `desc` and `errorMsg`. It also takes status props, but mostly pass to children via context for now.
- Refactors `prefixState` into `getStateClassnames` so the state logic can be shared.
- Deprecates the `row-padding` utility icon.

## [1.1.1]

### Changed

- `<Button>` now renders a `<div>` instead of `<button>` to address a Safari bug where applies faulty Flexbox rendering to `<button>` tags.

## [1.1.0]

### Changed

- API changes to `<EditableTextLabel>`:
  - `inEdit` prop now defaults to `undefined`, which means the component is **uncontrolled**.
  - When `inEdit` is set either `true` or `false`, the component is **controlled**
  - ~`onEditRequest`~ prop is removed in favor of new `onDblClick` callback. Users can decide when to update the edit state.
- Behavior changes to `<EditableTextLabel>`:
  - Custom element passed via `icon` now renders correctly under edit mode
  - Double touch on mobile devices also triggers `onDblClick` callback.
  - If component is **uncontrolled**, it auto enters edit mode on double clicks/touches and leaves on edit ends.

## [1.0.0]

### Added

- Add `<HeaderRow>` which is split into `left`, `center` and `right` tiers.
- Add `<List>` section that supports a title and a description block.
- Add simple `<ListRow>` with a Flexbox body for row components.
- Add `<ColumnView>` which holds a `header` above and a `footer` below its main body area.
- Add z-index `z()` sass helper. (Migrate from iC-framework)
- Add `escapable()` mixin, listening `Esc` key to trigger `onEscape` prop.
- Add page overlay component, `<Overlay>`.
- Add `<Popup>` component.
- Add 3 new icons for menu page purpose.

### Changed

- Improved tests coverage. (especially mixins & utils)
- Font weight of `<body>` is now set as 400 by default.
- `<Button>` active/hover colors are slightly darken.
- `<Button>` now takes a `primary` prop to make it bolder.
- `<EditableTextLabel>` only gets `autofocus` when it's also `inEdit`.

## [0.13.1]

### Added

- Set publish registry with `publishConfig` option.

### Fixed

- [deploy] Fix git auth while pushing new tag.
- [deploy] Commit files with `--all` option.

## [0.13.0]

### Added

- Add Apache License 2.0 for open-source.
- Add `Installation` and `Usage` contents in README.
- A new `<EditableBasicRow>` containing input logics is split from `<EditableText>`. (#63) Also supports choosing from `input` or `textarea` for its inner tag. (#64)
- Add shields on README. (#66)

### Changed

- Add `Installation` and `Usage` contents in README.
- `<EditableText>` is simplified to only hold status-related logic. (#63)
- `<TextInput>` now passes all unknown props to `<EditableText>` for convenience. (#63)
- `<EditableTextLabel>` is now the only component which manages the input value change with `onEditEnd` callback, as well as `Enter`/`Esc` key presses and input blurs. (#63)
- Flow type annotations for `<Editable-*>` components and `<TextInput>`. (#63)
- Turn CI service to TravisCI. (#66)
- Update `deloy.sh` and `ghpages.sh` scripts to fit TravisCI.
- Upgrade `node-sass` to v4.5.3 to fix error on Node 8.
- Replace `jest-junit` reporter by [Coveralls](https://coveralls.io/github/iCHEF/gypcrete), send coverage data to Coveralls after CI build.

## [0.12.1]

### Changed

- `<Text>` now displays `basic` label in multiple lines. If you want to truncate it to single line with ellipsis, pass `<TextEllipsis>` instead. (#60)

## [0.12.0]

### Added

- Add vscode workspace settings, included `search.exclude` option. (#48)
- Add Flow type configs.

### Changed

- Change jest `testRegex` pattern, run test files in any `__tests__` folder with `.test` or `.spec` suffix only. (#48)
- Rename webpack config from `webpack.prod` to `webpack.dist`. (#48)
- The following config files are moved to `configs/` folder: (#48, #55)
  - `.babelrc`
  - `.eslintrc.yml`
  - `.eslintignore`
  - `.stylelintrc.yml`
  - `fontello.config.json`
- Add `fillSpace` prop in `<InfiniteScroll>`, auto fill spaces with `onLoadMore` callback if its height is smaller than 2 times of container's height. (#57)
- Remove `disabled` prop in `<InfiniteScroll>`. (#57)
- The `basic` prop of `<BasicRow>` is no longer required. (#58)
- The following modules are now type-annotated by Flow: (#39, #58)
  - All helpers under `/utils`
  - Visual elements of `<BasicRow>`, `<Icon>`, `<StatusIcon>`, `<Tag>`, `<Text>`.

## [0.11.1]

### Changed

- Use `>=` for versioning in `engines` fields.

## [0.11.0]

### Added

- Migrate `@kadira/storybook` to `@storybook/react`. (#52)
- Add `<InfiniteScroll>` to perform an action when scrolls a specified distance from the bottom of page. (#45)

## Changed

- Support react element in `rowComp()`'s icon prop. (#45)

## [0.10.1]

### Added

- Add new `download` icon.

## [0.10.0]

### Added

- Add `<SwitchIcon>` to be used as a 64x32 icon.
- Add `<Switch>` row component.
- Add `<EditableText>` visual element which has an `<input type="text" />` inside.
- Add `<TextInput>` which contains `<EditableText>` and ignores normal text props like `basic`, `tag` and `aside`.
- Add `sinon` testing package to handling stub tests. (#38)
- Add `EnhancedPropTypes` helper. (#38)
- Add `<EditableTextLabel>` which can be turned into edit mode with `inEdit` prop.

### Changed

- `<IconLayout>` can now be tooltip-free by turning it off.
- Fix tests in `<Checkbox>`.
- `<BasicRow>` can now take `children` to render extra content.
- Lighten hover & active background color of row components. (#38)
- Filter out color and solid props in `<IconButton>`, they should be empty. (#38)
- Non-minified row components now take equal space in a flex row.
- `withStatus()` mixin now takes `withRef` option to hold ref to rendered component.

## [0.9.0]

### Added

- Add `fontello.config.json` at project root.
- Add inventory icons(`iventory-category` and `inventory-item`).
- Add [@kadira/storybook](https://github.com/storybooks/storybook/) to replace `demo/`.
- Create `examples/` folder and migrate component docs to stories.
- Create `addPropsTable()` custom addon to show component's propTypes in table, which modified from `addon-info`.
- Add `storybook` env in babelrc, which included cjs transpiler.
- Deploy built storybook to `gh-pages` branch with running `npm run ghpages`. (#35)
- Add [demo link](http://ichef.github.io/gypcrete) in README.

### Changed

- Ignore `public/` path in eslint.

### Removed

- Remove `demo/` folder, all examples migrated to `examples/`.
- Remove webpack base & demo config, only leave `config/webpack.prod`.
- Remove demo related dev dependencies and `react-hot-loader`.

## [0.8.1]

### Changed

- Vertical padding for row components are now `8px` instead of `4px`.
- Padding for `<SearchInput>` is `8px` both vertically and horizontally.

### Removed

- `<RowCompBody>` is removed due to padding change. [[ref]](https://github.com/iCHEF/gypcrete/commit/1bb5d0baf6).

## [0.8.0]

### Added

- Add `<Checkbox>` with `indeterminate` prop support.
- Add `<IconCheckbox>` for icon-only checkbox.
- Add test of `/index.js` to check if every component under `src/` is exported.

### Changed

- `<SearchInput>` now caches last-notified search value inside to prevent duplicated notifications.
- `<SearchInput>` now tries to notify search upon reset button click.
- Fix reversed flex alignment for `<RowComp>`.
- Fix `<Tooltip>` not showing its content.

## [0.7.2]

### Changed

- Fix `<SearchInput>` was not included in distribution bundle.

## [0.7.1]

### Changed

- Root `font-size` is changed to 16px to maintain compatibility with iC-framework.

## [0.7.0]

### Added

- Install `prop-types` package in `dependencies` as official recommended.
- Add new search and CRM icons.
- Add new `<SearchInput>`.
- Prefix component class names with `prefixClass()` helper.

### Changed

- Upgrade `react` & `react-dom` to v15.5.
- Migrate `PropTypes` to `prop-types` package instead of import it from main `React` object.
- Migrate `React.createClass` to `createReactClass` from `create-react-class` package.
- Upgrade `enzyme` to 2.8.2 to support React v15.5, also install `react-test-renderer`.
- `icState()` is renamed to `prefixState()` and add prefix with `prefixClass()` helper.
- ClassName and component prefixes are now `gyp-`

### Removed

- Remove deprecated `react-addons-test-utils` package.

## [0.6.1]

### Changed

- Fix deploy script that affects `npm publish`
- Deprecates `0.6.0` on npm, since that was published with wrong contents by accident.

## [0.6.0]

### Added

- Migrate row components:
  - `<Button>`
- Migrate visual elements:
  - `<Tooltip>` (now limits to top and bottom placements only)
  - `<AnchoredToolip>` (simplified to be more passive)
- Migrate HOC mixins:

  - `anchored()`: place Component near a given anchor. DOM offset calculated by `document-offset` package.
  - `renderToLayer()`: renders Component to another DOM node outside of React root.

- `<IconLayout>` for displaying status on an `<Icon>`.
- `<IconButton>` as an icon-only variant of `<Button>`.
- `randId()` helper for generating a random String to used on DOM nodes.
- Add stylelint to enforce consistent conventions and avoid errors in our stylesheets.

### Changed

- Improve interaction on Jenkins:
  - Generate jUnit test report.
  - Generate Cobertura coverage report.
  - Run `npm publish` with `NPM_TOKEN` env variables in `deploy.sh`.
- `<Tag>` now adapts to the color of its parent more actively.
- Fix `<Button>` should turn red on error state
- `wrapIfNotElement()` helper now takes an extra `via` param to change how `content` is passed to the `Wrapper` component.
- You can now strip the BEM block from output by calling `bem.toString({ stripBlock: true })`.

## [0.5.0]

### Added

- Add [html-webpack-plugin](https://github.com/jantimon/html-webpack-plugin) to serve demo bundles.
- Add webpack `ProgressPlugin` to show build progress.

### Changed

- `src/Text/*` is moved out to just `src/` to maintain a simple, flat directory structure and prevent import confusion. (See 542c7b9)
- Babel-transformed files in `lib/` and `es5/` no longer contain comments.
- `<BasicRow>` no longer handles the null-basic-prop situation, as `basic` prop was marked as required.
- Fixes Jest running on environments under a dot-directory.
- Renaming
  - `doc/` folder -> `demo/`.
  - `config/webpack.doc.js` -> `config/webpack.demo.js`.
  - BABEL-ENV, `server` -> `demo`.
  - bundled assets in dist, `bundle.(js|css)` -> `gypcrete.(js|css)`.
- Start the demo server with `npm run demo`, now the `start` script is an alias of `demo`.

## [0.4.0]

### Added

- Migrate the following components:

  - `<Icon>`
  - `<Tag>`
  - `<TextEllipsis>`
  - `<FlexCell>` (with modifications)
  - `<StatusIcon>` (with modifications)

- Add new components:

  - `<Text>`: the text part of a row component, pre-wrapped with `withStatus()` mixin.
  - `<TextLabel>`: the very basic row component containing an `<Icon>` and a `<Text>`.
  - `<RowCompBody>`: a layout wrapper.

- Add Helpers:

  - `icState()` for prefixing state class names.
  - `getComponentName()` for reading name of a React Component.
  - `wrapIfNotElement()` to ensure output will always be an HTML tag.

- Add HOC mixins:

  - `rowComp()`: handle shared appearance and behaviors for row components.
  - `withStatus()`: render `<StatusIcon>` and error msgs from context.

- Migrate `icBEM()` helper, but now it doesn't take an `BEMFactory` instance.
- Add `babel-plugin-module-resolver` and `eslint-import-resolver-babel-module` to config module alias.

### Change

- Move `babel-runtime` (required by `babel-plugin-tranform-runtime`) to `peerDependencies` instead of `devDependencies`. Because our Babel-transformed ES2015 modules **does** require it.

## [0.3.0]

### Added

- Add deploy script to work with Jenkins. It'll deploy to:
  - New commits in `develop` --> `dist` branch
  - New commits in `master` --> npm
- Add Jest for running tests.
- Add first test file for `src/index.js`

### Changed

- Update `.babelrc` to ignore test files on build and transform modules on test.
- Switch Babel preset to `babel-preset-env` from `babel-preset-latest`, since Babel recommends the former.

## [0.2.0]

### Added

- Add `eslint` and `eslint-config-ichef` rules for linting JS codes.
- Setup `.eslintrc.yml` to sepecify ESLint env and source type.
- Add `eslint-loader` to show linter results ASAP during development.
- Add `.sublimelinterrc` to exclude folders from being linted in SublimeText.

## [0.1.0]

### Added

- Basic Webpack 2 configs, working with the following loaders:

  - Babel (ES2015, 2016, 2017 & Stage-2)
  - Sass
  - Postcss + Autoprefixer

- `npm run build` should compile `src/` to 3 different targets:

  - `dist/`: bundled & minified production JS library + CSS file.
  - `lib/`: Babel-transformed **ES2015** JS modules (excluding CSS).
  - `es5/`: Babel-transformed **CommonJS** JS modules (excluding CSS).

- Add Babel plugin to strip CSS import lines from `lib/` and `es5/` modules.

- Add `webpack-dev-server` hosting documents from `doc/` folder, manually sepecify `doc/index.html` as dev server root.

- Add `react-hot-loader` to enable HOT on React components.
