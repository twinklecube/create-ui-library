# TwinkleCube UI

## Install in a React app

Install the npm package under the `ui-library` alias to use the import shown below.

```sh
npm install ui-library@npm:@twinklecube/create-ui-library "styled-components@^6.1.11"
```

For a local release build, run `npm run build` and `npm pack` in the library checkout. In the consumer app, use the same alias for the resulting tarball.

```sh
npm install ui-library@file:/path/to/twinklecube-create-ui-library-0.4.0.tgz
```

The required peers are React and React DOM at matching versions in `^18.3.1 || ^19.0.0`, and styled-components at `^6.1.11`. Keep the React version already used by your app. In a TypeScript app, install the corresponding major versions of `@types/react` and `@types/react-dom`.

```tsx
import { Card } from 'ui-library';

export default function App() {
    return <Card>Hello from TwinkleCube</Card>;
}
```

Card styles are applied automatically. MunichCard embeds its photo and WOFF2 font as data URLs, so it works without copying asset files into the app. If your app uses a Content Security Policy, allow `data:` in `img-src` and `font-src` to display those assets.

## Create and develop a component library

The scaffolder creates a library project with the TwinkleCube demo. Pass a directory name or use `.` for the current directory.

```sh
npx @twinklecube/create-ui-library ui-library
cd ui-library
npm start
```

The demo runs on port 3030. The repository's recommended development environment is Node.js 26.14.0 and npm 12.2.3. Use `nvm use` to select the Node version from `.nvmrc`.

Add components under `src/components` and export their public API through the component barrel files. To preview a component in the demo, add its `.twinklecube.tsx` example and register it in the demo's `SideNav` and `Container`.

The demo supports CSS, Sass and Less, including CSS modules, and includes styled-components. To use Emotion in your own library, install `@emotion/styled`.

## Verify a release

Run the smoke test from a library checkout with its development dependencies installed.

```sh
npm run test:release
```

The smoke test needs npm registry access and headless Chrome. It uses installed Google Chrome by default. Set `CHROME_PATH` to a Chrome or Chromium executable to use a different installation.

The test builds and packs the library, inspects the tarball, and installs it into temporary Vite + React + TypeScript apps. It checks Node's CommonJS and ESM entry points, TypeScript resolution, Card styling, and MunichCard's image and font in both Vite development and production under React 18 and 19.

[Report an issue](https://github.com/twinklecube/create-ui-library/issues)
