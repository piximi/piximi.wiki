# Version Control

Additional info in [private wiki](https://new.ipwiki.app/piximi).

## Pull requests

All code changes should be done in a separate branch and submitted as a pull request, before they are incorporated into the `main` production branch.

## Commit Messages

![xkcd_commit](https://imgs.xkcd.com/comics/git_commit.png)

We use a custom commit style, loosely based on but not adherent to [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/).

The top line (subject) should be prefixed with a `[<tag1>, <tag2>, ...]`, where a tag can be one of:
* `fix` (bug fix)
* `add` (add files/code)
* `del` (delete/remove files/code)
* `mod` (modify variable/function/file/directory/etc names)
* `opt` (refactor/optimize code)
* `clean` (clean up, e.g removing unused imports)
* `install` install new npm package(s)
* `remove` remove npm package(s)
* `merge` or `rebase`

The subject line (after the tags) should also start with a capital letter, and should be short (50 chars or less). Do not end the subject line with a period. Use an imperative mood in the subject, i.e. written as though issuing a command or instruction. This is opposed to indicative mood, i.e. written as though reporting facts.

Good:
* `[add] Add cropping to the preprocessing pipeline`
* `[opt, clean] Speed up interleaving of channels`

Bad:
* `cropping was added to the image preprocess pipeline. also clean up a few lines of cruft`
  * not tagged
  * not capitalized
  * several sentences
  * indicative mood
  * more than 50 chars
* `[FIX] More fixes for broken stuff`
  * vague
  * indicative mood
  * tags should be lowercase

A rule of thumb for getting the mood right, excluding the tag and the capitalization, the subject line should be able to complete the following sentence: "If applied, this commit will __your subject line here__"

Separate subject and body with a blank line.

The content of the body should be a description of the motivation behind the change, and what is achieved by it, not how the changes were made. Explain the problem being solved. The code explains the how.

If relevant tag related issues, or resolved issues. For example:
* resolves: #321
* see also: #456, #457

# Packages

Last updated: `2/5/2025`

Below is a list of packages used by Piximi along with their general use. Where necessary, the motivation behind including a given package has been elaborated, and its integration within Piximi described.

## Primary Packages

In general, the packages which play the largest roles are Typescript, React, Redux (as well as the Redux Toolkit wrapper), MUI, and Tensorflow.js. Proficiency is needed with each in order to understand and develop on the codebase.

## Dependencies

#### React

- [react](https://www.npmjs.com/package/react)
    - [React]((https://react.dev/) is a library for creating user interfaces.
    - The `react` package contains only the functionality necessary to define React components.
    - It is used together with a React renderer, `react-dom`, which targets the web.
    - Piximi: Used throughout the app.
- [react-dom](https://www.npmjs.com/package/react-dom)
    - Entry point to the DOM and server renderers for React.
    - Piximi: Used throughout the app.
- [react-router-dom](https://reactrouter.com/)
    - Client-side routing for React.
    - Annotator and Measurements are separate routes from the main view in Piximi.

#### State Management

- [@reduxjs/toolkit](https://redux-toolkit.js.org/)
    - The official, opinionated, batteries-included toolset for efficient Redux development.
    - Wrapper around [Redux](https://redux.js.org/), which offers an opinionated, batteries-included toolset and API.
    - Helps slim down boilerplate redux code, and simplify configuration of the store.
    - Piximi: Used throughout the app.
- [react-redux](https://react-redux.js.org/)
    - React bindings for [Redux](https://redux.js.org/).
    - Has peer dependency of `@reduxjs/toolkit`.
    - Its [purpose](https://blog.isquaredsoftware.com/2018/11/react-redux-history-implementation/) is to subscribe to the store, check to see if the data a component wants has changed, and re-render the component if so.
- [redux-logger](https://www.npmjs.com/package/redux-logger)
    - Logger middleware for Redux actions.
    - Note: Must be last middleware in chain.
    - Piximi: Used throughout the app to log action dispatches to console.
- [immer](https://www.npmjs.com/package/immer)
	- Simplifies immutable state management with a mutable-like API.
	- Reduces boilerplate in complex state updates.

#### React Components & Utilities
Pixmi makes heavy use of [MUI](https://mui.com) for styling.

- [@mui/material](https://mui.com/)
    - Component library.
    - Usually integrated with [Material Design](https://material.io/design/introduction), but custom design systems also supported.
    - Has peer dependencies of `@emotion/react` and `@emotion/styled`
    - Piximi: Used application-wide for various components (e.g. buttons, dialogs, inputs, etc.), and for defining styling themes for them.
- [@emotion/react](https://www.npmjs.com/package/@emotion/react)
    - Simple styling in React.
    - Sub-packages of larger [Emotion](https://emotion.sh/docs/introduction) library.
    - Needed because it's a peer dependency of `@mui/material`.
- [@emotion/styled](https://www.npmjs.com/package/@emotion/styled)
    - Emotion's [Styled](https://emotion.sh/docs/styled) API for `@emotion/react`.
    - Emotion is the default styling solution for MUI.
    - Well be used in favor of `@mui/styles` (below) by Piximi for defining the styles (CSS) for most components.
- [@mui/x-data-grid](https://www.npmjs.com/package/@mui/x-data-grid)
	- High-performance, customizable table component with sorting, filtering, and pagination.
	- Optimized for large datasets with virtual scrolling.
	- Piximi: Used to display measurement data.
- [@mui/x-tree-view](https://www.npmjs.com/package/@mui/x-tree-view)
	- Hierarchical tree view component for displaying nested data structures.
	- Supports keyboard navigation and lazy loading.
	- Piximi: Used to display measurement and split options.
-  [@mui/icons-material](https://mui.com/components/material-icons/)
    - Provides Google [Material icons](https://fonts.google.com/icons) packaged as a set of MUI [SvgIcon](https://mui.com/api/svg-icon/) components.
    - Has peer dependency of `@mui/material`.
    - Pixmi: Used throughout application for various icons.
- [@fontsource/material-icons](https://www.npmjs.com/package/@fontsource/material-icons)
	- Self-hosted Material Icons font, eliminating external CDN dependencies.
	- Supports variable font weights and subsets.
	- Used in Storybooks
- [@fontsource/roboto](https://www.npmjs.com/package/@fontsource/roboto)
	- Self-hosted Roboto font package for consistent typography.
- [react-error-boundary](https://www.npmjs.com/package/react-error-boundary)
	- Provides error boundaries to catch React component errors gracefully.
	- Allows custom error fallback UI and logging.
- [react-resizable-panels](https://www.npmjs.com/package/react-resizable-panels)
	- React component for creating resizable split panels in UIs.
	- Supports dynamic layout changes with smooth resizing.
	- Piximi: Used to separate measurement plots and controls.
- [react-window](https://www.npmjs.com/package/react-window)
	- Virtualized list and grid components for rendering large datasets efficiently.
	- Helps prevent performance issues when dealing with thousands of DOM nodes.
	- Piximi: Used to display images in the main image grid.
- [konva](https://konvajs.org/)
    - HTML5 2d Canvas library for desktop and mobile applications.
    - Used alongside `react-konva`.
    - **TODO**: Evaluate `draggable: true` against React DND.
    - Pixmi: Used heavily by the annotator for various type definitions needed for the use of `react-konva`.
- [react-konva](https://www.npmjs.com/package/react-konva)
    - Canvas oriented library for drawing complex canvas graphics using React.
    - It provides declarative and reactive bindings to the [Konva Framework](https://konvajs.org/).
    - Is a peer dependency of the `konva` package.
    - Piximi: Used by the annotator for working with HTML5 canvas library.
-  [react-color](http://casesandberg.github.io/react-color/)
    - A Collection of 13 Color Pickers (e.g. Sketch, Photoshop, Chrome, Github, Twitter, Material Design)
    - Piximi: used to pick colors for categories (classification labels)
- [React DND](https://react-dnd.github.io/react-dnd/about)
    - [react-dnd](https://www.npmjs.com/package/react-dnd)
        - Set of utilities for implementing Drag and drop interfaces in React.
    - [react-dnd-html5-backend](https://react-dnd.github.io/react-dnd/about)
        - Enables `react-dnd` to access the [HTML 5 Drag and Drop API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API).
    - Piximi: used for dragging and dropping files into and within the annotator.
    - **TODO**: integrate app-wide (e.g. dragging and dropping images into and within within the image grid).

#### Data Visualization & Charting (Nivo)
- [@nivo/core](https://www.npmjs.com/package/@nivo/core)
	- Core utilities for building customizable data visualizations with React.
	- Provides animations, interactivity, and theme support.
- [@nivo/colors](https://www.npmjs.com/package/@nivo/colors)
	- Color schemes and utilities for consistent Nivo chart styling.
	- Supports categorical and sequential color scales.
- [@nivo/heatmap](https://www.npmjs.com/package/@nivo/heatmap)
	- Heatmap chart component for visualizing dense matrix-like data.
- [@nivo/line](https://www.npmjs.com/package/@nivo/line)
	- Line chart component for displaying trends and time-series data.
- [@nivo/marimekko](https://www.npmjs.com/package/@nivo/marimekko)
	- Marimekko chart component for showing categorical distributions.
- [@nivo/scales](https://www.npmjs.com/package/@nivo/scales)
	- Scale utilities for adjusting axes and data mapping in Nivo charts.
	- Supports linear, logarithmic, and time scales.
- [@nivo/scatterplot](https://www.npmjs.com/package/@nivo/scatterplot)
	- Scatterplot component for visualizing point-based datasets.
- [@nivo/swarmplot](https://www.npmjs.com/package/@nivo/swarmplot)
	- Swarm plot component for displaying grouped and distributed points.
	- Helps visualize density and clustering in datasets.

#### File I/O & Data Handling
- [file-saver](https://www.npmjs.com/package/file-saver)
    - Package for [FileSaver.js](https://github.com/eligrey/FileSaver.js)
    - [Saving generated files on the client-side](https://eligrey.com/blog/saving-generated-files-on-the-client-side/).
    - Piximi: Used by the annotator to save annotations and project files.
- [jszip](https://www.npmjs.com/package/jszip)
    - A library for creating, reading and editing .zip files with JavaScript.
    - Piximi: Used by the annotator for exporting annotations.
- [zarr](https://www.npmjs.com/package/zarr)
	- Library for reading and writing chunked, compressed N-dimensional arrays.
	- Piximi: Used when saving projects.
- [dicom-parser](https://www.npmjs.com/package/dicom-parser)
	- Efficient DICOM (Digital Imaging and Communications in Medicine) file parser.
	- Enables reading metadata and pixel data from medical images.


#### Image Handling
- [image-js](https://www.npmjs.com/package/image-js)
    - Advanced image processing and manipulation in JavaScript.
    - Piximi: Used by the annotator for the bulk of its image processing.
-  

#### Algorithms & Utilities

- [@tensorflow/tfjs](https://www.tensorflow.org/js)
    - [TensorFlow](https://www.tensorflow.org/) for the browser.
    - WebGL Hardware-accelerated JavaScript library for training and deploying machine learning models.
    - The [tfjs monorepo](https://github.com/tensorflow/tfjs) contains the logic and scripts combining several packages, including `@tensorflow/tfjs` and `@tensorflow/tfjs-vis`.
    - Piximi: Used by the classifier and segmenter to train models, and perform inference.
- [@tensorflow/tfjs-vis](https://github.com/tensorflow/tfjs/tree/master/tfjs-vis)
    - Library for in browser visualization intended for use with Tensorflow.js.
    - Piximi: Used by the classifier and segmenter to visualize model performance in training.
- [lodash](https://lodash.com/)
    - A utility library.
    - Piximi: Used throughout application, particularly in the annotator.
- [uuid](https://www.npmjs.com/package/uuid)
    - For the creation of [RFC4122](https://www.ietf.org/rfc/rfc4122.txt) UUIDs
    - Piximi: Used throughout the application to assign categories and images unique ids.
- [imjoy-rpc](https://www.npmjs.com/package/imjoy-rpc)
	- Remote procedure call framework for communication between different environments.
	- Used to run some segmentation models as well
- [semver](https://www.npmjs.com/package/semver)
	- Implements semantic versioning logic for version comparisons.
	- Piximi: Used to maintain compatibility between Piximi projects created using previous versions of Piximi
- [stacktrace-js](https://www.npmjs.com/package/stacktrace-js)
	- Extracts stack traces from JavaScript errors for better debugging.
	- Supports stack trace parsing across multiple browsers.
- [ngraph](https://github.com/anvaka/ngraph)
    - Set of graph related algorithms.
    - [ngraph.graph](https://www.npmjs.com/package/ngraph.graph)
        - Graph data structure.
    - Piximi: Used in the annotator for the magnetic annotation tool.
- [ts-priority-queue](https://www.npmjs.com/package/ts-priority-queue)
    - Provides an O(log n) approach to priority queue insertions and removals.
    - Written for use with Typescript.
    - Pixmi: Used in the annotator.
-  [fp-ts](https://gcanti.github.io/fp-ts/)
    - Peer dependency of `io-ts` providing Typescript oriented functional programming capabilities
-  [io-ts](https://gcanti.github.io/io-ts/)
    - Type checking at runtime for I/O data (e.g. project files); works well with static Typescript
-  [memoize-one](https://www.npmjs.com/package/memoize-one)
	- Memoization utility that only recalculates results when inputs change.
	- Useful for optimizing expensive computations in React components.
-  [use-sound](https://www.npmjs.com/package/use-sound)
    - Custom React Hook for sound effects.
    - Piximi: Used in the annotator for sound effects. Loads mp3s and plays them when creating/deleting annotations.
    - **TODO**: Implement app-wide (e.g. training complete).
- [web-vitals](https://github.com/GoogleChrome/web-vitals)
    - The web-vitals library is a tiny (~1K), modular library for measuring all the [Web Vitals](https://web.dev/vitals/) metrics on real users, in a way that accurately matches how they're measured by Chrome and reported to other Google tools.

## Dev Dependencies

#### Linting & Code Formatting

- ESLint & Prettier-related
	- [eslint](https://www.npmjs.com/package/eslint)
		- JavaScript linter enforcing best practices and coding standards.
		- Highly customizable with plugins and rule configurations.
	- [@eslint/js](https://www.npmjs.com/package/@eslint/js)
		- Core ESLint package containing fundamental JavaScript rules.
		- Required as a dependency for ESLint configurations.
	-  [prettier](https://www.npmjs.com/package/prettier)
	    - Opinionated code formatter, enforcing consistent code styling by parsing the code and re-printing it with its own rules.
	- [eslint-config-prettier](https://www.npmjs.com/package/eslint-config-prettier)
		- Disables conflicting ESLint rules when using Prettier for formatting.
		- Ensures ESLint focuses on code quality rather than code style.
	- [eslint-plugin-prettier](https://www.npmjs.com/package/eslint-plugin-prettier)
		- Runs Prettier as an ESLint rule, enforcing formatting during linting.
		- Helps unify formatting and linting into a single workflow.
	- [eslint-plugin-react](https://www.npmjs.com/package/eslint-plugin-react)
		- Provides React-specific linting rules for better code quality.
		- Enforces best practices like hooks rules and prop validation.
	-  [eslint-plugin-storybook](https://www.npmjs.com/package/eslint-plugin-storybook)
		- ESLint rules specific to Storybook best practices.
		- Helps maintain consistency in writing and organizing stories.
-  TypeScript Linting
	- [@typescript-eslint/eslint-plugin](https://www.npmjs.com/package/@typescript-eslint/eslint-plugin)
		- Provides TypeScript-specific linting rules, extending ESLint capabilities.
		- Helps enforce TypeScript best practices like type safety and no implicit any.
	- [@typescript-eslint/parser](https://www.npmjs.com/package/@typescript-eslint/parser)
		- Allows ESLint to understand TypeScript syntax and types.
		- Enables TypeScript linting without removing type annotations.
	- [typescript-eslint](https://www.npmjs.com/package/typescript-eslint)
		- Enforces best practices like hooks rules and prop validation.
		- Supports rules for TypeScript-specific features like interfaces and generics.

#### TypeScript & Type Definitions

-  Type Definitions (@types/...)
	- [@types/file-saver](https://www.npmjs.com/package/@types/file-saver)
	    - Typescript type definitions for `FileSaver.js`
	    - For use with `file-saver` package.
	- [@types/node](https://www.npmjs.com/package/@types/node)
	    - Typescript type definitions for [Node.js](https://nodejs.org/en/)
	- [@types/react-dom](https://www.npmjs.com/package/@types/react-dom)
	    - Typescript type definitions for [React](https://reactjs.org/).
	    - For use with the `react-dom` package.
	- [@types/react](https://www.npmjs.com/package/@types/react)
	    - Typescript type definitions for [React](https://reactjs.org/).
	    - For use with the `react` package.
	- [@types/react-color](https://www.npmjs.com/package/@types/react-color)
	    - Typescript type definitions for the [react-color](https://github.com/casesandberg/react-color/) package.
	- [@types/react-redux](https://www.npmjs.com/package/@types/react-redux)
	    - Typescript type definitions for the [react-redux](https://github.com/reduxjs/react-redux) package.
	- [@types/redux-logger](https://www.npmjs.com/package/@types/redux-logger)
	    - Typescript type definitions for the [redux-logger](https://github.com/LogRocket/redux-logger) package.
	- [@types/lodash](https://www.npmjs.com/package/@types/lodash)
	    - Typescript type definitions for [Lo-Dash](https://lodash.com/).
	    - For use with the `lodash` package.
	- [@types/uuid](https://www.npmjs.com/package/@types/uuid)
	    - Typescript type definitions for the [uuid](https://github.com/uuidjs/uuid) package.
	- [@types/semver](https://www.npmjs.com/package/@types/semver)
		- Typescript type definitions for the [semver] package
		
- TypeScript & Utilities
	- [typescript](https://www.typescriptlang.org/) 
	    - Static type analysis for JavaScript.
	- [tslib](https://www.npmjs.com/package/tslib)
		- Runtime helper library for TypeScript transpiled output.
	- [ts-node](https://www.npmjs.com/package/ts-node)
		- Allows running TypeScript files directly in Node.js.
	- [ts-prune](https://www.npmjs.com/package/ts-prune)
		- Detects and removes unused TypeScript exports to keep codebases clean.
		- Helps optimize build times by reducing dead code.


#### Testing & Mocking
Testing in Piximi currently has low code coverage. The short-term plan is to begin implementing unit tests on components; while the longer term plan is to move to continuous integration and test-driven development.

- [vitest](https://www.npmjs.com/package/vitest)
	- Vite-native test runner with Jest-compatible API and built-in coverage support.
	- Provides fast, parallel test execution with instant feedback.
- [happy-dom](https://www.npmjs.com/package/happy-dom)
	- Lightweight, fast alternative to JSDOM for simulating a browser DOM environment.
- [canvas](https://www.npmjs.com/package/canvas)
	- Node.js implementation of the HTML5 Canvas API for rendering graphics.
- [playwright](https://playwright.dev/) 
	- To allow end-to-end testing by simulating actions on browsers.
- [@playwright/test](https://www.npmjs.com/package/@playwright/test) 
	- Needed for playwright configuration file.

#### Storybook & UI Component Development
- Storybook Core
	- [storybook](https://www.npmjs.com/package/storybook)
		- Isolated UI development environment supporting multiple frameworks
		- Provides an interactive way to test, document, and showcase UI components.
	-  [@storybook/react](https://www.npmjs.com/package/@storybook/react)
		- Storybook integration for React components.
		- Supports automatic prop documentation and live previews.
	- [@storybook/react-vite](https://www.npmjs.com/package/@storybook/react-vite)
		- Optimized Storybook setup using Vite instead of Webpack.
		- Speeds up Storybook builds and hot reload times.
		
- Storybook Add-ons
	- [@storybook/addon-essentials](https://www.npmjs.com/package/@storybook/addon-essentials)
		- Bundles key Storybook add-ons, including Docs, Controls, and Actions.
		- Simplifies the setup process by including common debugging tools.
	- [@storybook/addon-interactions](https://www.npmjs.com/package/@storybook/addon-interactions)
		- Allows testing of user interactions directly within Storybook stories.
		- Integrates well with testing libraries.
	- [@storybook/addon-links](https://www.npmjs.com/package/@storybook/addon-links)
		- Enables navigation between different stories within Storybook.
		- Useful for building UI component flows and state transitions.
	- [@storybook/addon-themes](https://www.npmjs.com/package/@storybook/addon-themes)
		- Adds theme-switching capabilities to Storybook for UI testing in different themes.
		- Supports dynamic theme changes without restarting Storybook.
	- [@storybook/blocks](https://www.npmjs.com/package/@storybook/blocks)
		- Provides MDX-based (Markdown + JSX) documentation tools for Storybook.
		- Allows writing rich, interactive documentation alongside UI components.

#### Build & Automation Tools

- Package Managers & Build Tools
	- [pnpm](https://www.npmjs.com/package/pnpm)
		- Uses a content-addressable store to avoid redundant package installations, saving disk space.
		- Strict node_modules structure prevents hidden dependencies, improving project stability.
	- [vite](https://www.npmjs.com/package/vite)
		- Fast, modern frontend build tool with instant server start and hot module replacement (HMR).
		- Optimized for ES modules, making it faster than traditional bundlers like Webpack.
	- [@vitejs/plugin-react](https://www.npmjs.com/package/@vitejs/plugin-react)
		- Official Vite plugin enabling React Fast Refresh for instant state-preserving updates.
		- Supports automatic JSX transformation and React-specific optimizations.
	- [vite-tsconfig-paths](https://www.npmjs.com/package/vite-tsconfig-paths)
		- Resolves TypeScript path aliases in Vite projects automatically.
		- Helps maintain cleaner import paths by avoiding relative imports like ../../../.
	- [jiti](https://www.npmjs.com/package/jiti)
		- Runtime JavaScript/TypeScript compiler, useful for dynamic imports.

- Code & Git Hooks
	-  [husky](https://typicode.github.io/husky/#/)
	    - Git hooks.
	    - Used to lint commit messages, run tests, lint code, etc. when committing and pushing.
	-  [lint-staged](https://www.npmjs.com/package/lint-staged)
	    - Run linters against staged git files.

- Miscillaneous
	- [globals](https://www.npmjs.com/package/globals)
		- Provides a list of known global variables in different JavaScript environments.
		- Helps prevent accidental variable name conflicts.

#### Machine Learning & Data Processing

- [@tesnorflow/tfjs-node](https://www.npmjs.com/package/@tensorflow/tfjs-node)
    - CPU TensorFlow.Js for node.js
    - Use in testing only.

# Code Structure
## Import Order
When working within a file or creating a new file, the order of imports should be consistent. 
* The use of named imports should be prioritized when possible. 
* When importing components from the same component subdirectory (i.e. `src/components/annotator`) use absolute imports.  Otherwise use relative imports.

The order of imports should move from external to internal in the following manner...

1) Built-in
```javascript
import fs from "fs";
```
2) External (grouped by module beginning with "react" and then "react-redux" and ending with @mui -- use named imports when possible)
```javascript
import React from "react";
import {} from "react-redux";
...
import {} from "@mui/material";
import {} from "@mui/material-icon";
```
3) Internal hooks
```javascript
import {} from "hooks";
```
4) Internal components (ordered from least to most related)
```javascript
import {} from "components/common";
import {} from "../Parent"
import {} from "./Sibling"
import {} from "./"
```
5) Redux Store (no particular order)
```javascript
import {} from "store/classifier";
import {} from "store/segmenter";
...
```
6) Types
```javascript
import {} from "types";
```
7) Utils
```javascript
import {} from "utils/"
```
8) Etc.
```javascript
import {} from "data";
import {} from "colorPalette";
etc...
```

## Documentation

### Piximi Help dialogs

Basic instructions on how to use Piximi (i.e. labeling and annotating images) are described in the help dialogs in the Classifier and Annotator. Follow this short description on how to edit the Help content:<br>
Clone the Piximi repository and create a new branch by running `git checkout -b <someBranchName> origin/master`. If you already have a local copy of the repository on your machine run `git fetch --all` to update your local copy before creating a new branch.<br><br>
The content of the HelpDialogs can be found in `src/components/common/Help/HelpContent/AnnotatorHelpContent.json` and `src/components/common/Help/HelpContent/ClassifierHelpContent.json`.<br>
The `.json` files contain a list of topics (e.g. "Open images") that are further divided into subtopics (e.g. "Deleting images"). 
Each subtopic has a property "subtitle" and a list of "descriptions". The descriptions in the Help dialogs should be short and precise. To add a new topic or subtopic, simply add a new object to the corresponding list. Apart from these `.json` files no other files need to be changed for editing the HelpDialog content.<br><br>
Push your changes to the documentation by executing the following commands:<br>
`git commit -a -m "<some descriptions of what you changed>"`<br>
`git push origin HEAD`<br>
Go to the Piximi GitHub page and create a pull request for your changes.

## HotKeys
Keyboard shortcuts are implemented using the a custom hotkey hook library. Each hotkey needs to be registered with a "hotkeyView" which lives in a stack in the applicationSlice. Each view type is stored in the `HotkeyView` Enum in the `Settings.ts` type file. The following code creates a hotkeyView and registers `shift+c` as a keyboard shortcut to select the `ColorAnnotation` tool in the Annotator:

```
//Settings.ts

export enum HotkeyView {
  Annotator
}

...
```
```
//AnnotatorView.ts

import { useHotkeys } from "hooks";
import { HotkeyView } from "types";

import { registerHotkeyView, unregisterHotkeyView } from "store/application";

... 

useHotkeys("shift+c", () => {
    dispatch(setOperation({ operation: ToolType.ColorAnnotation }));
  },
  HotkeyView.Annotator
);

useEffect(() => {
  dispatch(registerHotkeyView({ hotkeyView: HotkeyView.Annotator }));
  return () => {
    dispatch(unregisterHotkeyView({}));
  };
}, [dispatch]);

...

```

The code in the `useEffect` pushes the view onto the hotKeyStack on component mount, and pops it on unmount.

### Dialogs
User should be able to cancel dialogs by pressing `esc` and confirm their input by pressing `enter`. By setting the `onClose` prop in a dialog component `<Dialog onClose={onClose} open={open}>` pressing `esc` automatically closes the dialog. Setting hotkeys on dialogs is different from ordinary components, since dialogs are aways mounted. To use a dialog with hotkeys you must use `useDialogHotkey()` and pass in the HotkeyView, instead of using the `useDialog()` hook. The following code creates a hotkey dialog and registers `enter` as a keyboard shortcut for the `CreateCategoryDialog`:

```
//CreateCategoryItem.tsx

import {useDialogHotkey} from "hooks";
import { HotkeyView } from "types";

...

export const CreateCategoryItem = (props: CreateCategoryItemProps) => {
  
  ...

  const { onClose, onOpen, open } = useDialogHotkey(
    HotkeyView.CreateCategoryDialog
  );

  return (
    <>
     ...

      <CreateCategoryDialog
        categoryType={categoryType}
        onClose={onClose}
        open={open}
      />
    </>
  );
};
```
```
//CreateCategoryDialog.tsx

import {useHotkeys} from "hooks";
import { HotkeyView } from "types";

...

export const CreateCategoryDialog = ({
  categoryType,
  onClose,
  open,
}: CreateCategoryDialogProps) => {

  useHotkeys(
    "enter",
    () => {
      onCreate();
    },
    HotkeyView.CreateCategoryDialog,
    { enableOnTags: ["INPUT"] },
    [onCreate]
  );

 ...

};
```
The ` {enableOnTags: ["INPUT"] } ` argument enables the use of the hotkey when an input tag is focused.

# Testing

End to End testing is done using Playwright and unit testing is done using Vitest.

## Playwright
Playwright is extensively used to do end-to-end testing and is suitable to simulate user actions. It’s kind of similar to React Testing Library and Vitest browser mode, as we need the application or component to be rendered and need access to the DOM. Playwright launches the whole application (so essentially renders it) in the browser and gives access to the DOM. The test cases to simulate user behaviour and test are written in Playwright in the Piximi application.


The Playwright test configuration file that sets up end-to-end testing for a web application. Here's what it configures:
```typescript
export default defineConfig({
  testDir: "./e2e",
  /* Run tests in files in parallel */
  fullyParallel: true,
  /* Fail the build on CI if you accidentally left test.only in the source code. */
  forbidOnly: !!process.env.CI,
  /* Retry on CI only */
  retries: process.env.CI ? 2 : 0,
  /* Opt out of parallel tests on CI. */
  workers: process.env.CI ? 1 : undefined,
  /* Reporter to use. See https://playwright.dev/docs/test-reporters */
  reporter: "html",
  /* Shared settings for all the projects below. See https://playwright.dev/docs/api/class-testoptions. */
  use: {
    /* Collect trace when retrying the failed test. See https://playwright.dev/docs/trace-viewer */
    trace: "on-first-retry",
  },

  /* Configure projects for major browsers */
  projects: [
    {
      name: "chromium",
      use: { ...devices["Desktop Chrome"] },
    },

    {
      name: "firefox",
      use: { ...devices["Desktop Firefox"] },
    },

    {
      name: "webkit",
      use: { ...devices["Desktop Safari"] },
    },

    /* Test against mobile viewports. */
    /* TODO*/
    // {
    //   name: 'Mobile Chrome',
    //   use: { ...devices['Pixel 5'] },
    // },
    // {
    //   name: 'Mobile Safari',
    //   use: { ...devices['iPhone 12'] },
    // },
  ],
}); 
```

**Test Setup:**
- Tests are located in the `./e2e` directory
- Runs tests in parallel for faster execution
- Prevents accidental `test.only` commits in CI environments

**CI/Local Differences:**
- CI: 2 retries on failure, single worker (no parallel execution)
- Local: No retries, parallel execution enabled

**Reporting & Debugging:**
- Uses HTML reporter for test results
- Captures traces only when retrying failed tests (helpful for debugging)

**Browser Testing:**
- Tests run across three major browsers: Chrome, Firefox, and Safari
- Uses Playwright's device presets for consistent browser configurations
- Mobile testing is prepared but commented out for future use

Test cases in Playwright start by navigating the page to a URL. After that, the test can interact with the page elements. So, we need to launch our application on localhost first and then run our test cases. A sample test case would look like this:

```typescript
test("Documenation", async () => {
  const browser = await chromium.launch();
  const context = await browser.newContext();
  const page = await context.newPage();
  await page.goto("http://localhost:3000/");
  const documentationButton = page.getByTestId("documentation");
  await expect(documentationButton).toHaveAttribute(
    "href",
    "https://documentation.piximi.app"
  );
  const [newTab] = await Promise.all([
    page.context().waitForEvent("page"),
    documentationButton.click(),
  ]);
  await newTab.waitForLoadState();
  await expect(newTab).toHaveURL("https://documentation.piximi.app/intro.html");
});

```

The above test case checks if the Documentation link is working properly and if it’s navigating to the correct URL.

To add this to our workflow, a new GitHub workflow is added in playwright.yml. This workflow launches the application on localhost and runs the Playwright test cases.

