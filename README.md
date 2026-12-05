# twinklecube is a React ui component library for developers
### *typescript, react 19, node 22*

<h2>Install:</h2>

`npx @twinklecube/create-ui-library@latest ui-library`\
Here the 'ui-library' is the package/directory name... so, it's your choice\
This command will create a folder called 'ui-library' and install the project there


Or install the package in the current directory\
`npx @twinklecube/create-ui-library .`

**This guide assumes the ui library name is `ui-library`*

## Recommended local development setup
Include the ui-library and the app (eg. my-app) in a npm workspace.\
(*or any other workspace. This guide follows the npm workspace approach.*)

```
my-monorepo/
├── ui-library/
├── my-app/
└── package.json
```

In `my-monorepo/package.json` add the following:
```json
{
  "private": true,
  "workspaces": [
    "ui-library",
    "my-app"
  ]
}
```

In `my-app/package.json` add inside `dependencies`: 
```
{
    ...
    "dependencies": {
        "ui-library": "1.0.0",
        ...
    }
    ...
}
```
**Make sure to change the name and version accordingly*

From the monorepo root folder, run the following command:\
`npm install`

Inside the `ui-library` folder, run the following command:\
`npm run dev`

Inside the `my-app` folder, run the following command:\
`npm run dev`

Now you are good to go with the development. Your changes inside the `ui-library` will be reflected live in `ui-library app` dashboard as well as in the `my-app`.

## Production setup
1. Push your ui library to a git repository
2. Install the git repo in your react app *(eg. in my-app, npm install github:twinklecube/ui-library)*
3. Import your UI components in any of the components in your react app and use them *(eg. in App.tsx in my-app, import { Card } from '@twinklecube/ui-library')*

And thet's it.. you are good to go.´ 🚀



## UI Library specifications

<ul>
    <li>React 19</li>
    <li>typescript</li>
    <li>css, css modules</li>
    <li>scss/sass, modules</li>
    <li>less, less modules</li>
    <li>styled-components</li>
    <li>@emotion</li>
</ul>

## Documentation

css and modules, sass/scss and modules, less and 
modules as well as styled-components are enabled in default

### How to create a new component
 - Create a new folder inside src > components with your component name. (eg. 'button')
 - Inside the newly created folder, create your corrensponding react file.\
        *(eg. Button.tsx)*

### How to include your component in the twincklecube dashbord
- Inside the component folder created previously, create the corresponding .twinklecube.tsx file\
*(eg. `Button.twinklecube.tsx`)*
- Inside this file import the component file\
`import Button from './Button'`
- Try out the component with the props, types, etc... you have defined.\
you can see an example component `Chip`.
- Inside the `twinklecube > components` folder, in the `SideNav` component, create a new route for the newly created component\
*you may follow the pattern*
- Inside the `twinklecube > components` folder, in the `Container` component import the new `.twinklecube.tsx` component.\
        *eg.\
        `import ButtonTwinklecube from "../../../src/components/button/Button.twinklecube"`\
        and expose the component to the route created previously\
        you may follow the pattern*
- Now you are good to go!!!\
Your component is on the twinklecube dashboard. 

### styled-components

styled-components are installed and ready to use\
just import as usual and that's it\
`import styled from "styled-components"`

### @emotion
- install emotion.\
`npm i @emotion/styled`\
- then, just import as usual. you are good to go.\
`import styled from @emotion/styled`

### Assets - images/fonts

assets are copied in to the `dist` folder and NOT base64 encoded

Following formats are supported
- Image formats: `jpg, jpeg, svg, png, gif, webp`
- Font formats: `woff2, woff, eot, ttf, otf`

#### Add any other image or font format

- Step 1: open `webpack.config.js` which is located at the root of the project
- Step 2: find `test: /\.(jpg|jpeg|png|gif|svg|webp|woff|woff2|eot|ttf|otf)$/i`
- Step 4: include the new file/format extension in this list seperated by a pipe character
- Step 5: open `rollup.config.mjs` which is located at the root of the project
- Step 6: find `include : [
'**/*.svg', '**/*.png', '**/*.jp(e)?g', '**/*.gif', '**/*.webp', '**/*.woff2', '**/*.woff',
'**/*.ttf', '**/*.otf', '**/*.eot'
]`
- Step 7: include the new file/format extension in this array seperated by a comma. eg `'**/*.your-file-extension'`
- Step 8: open `module.d.ts` which is located in the src folder
- Step 9: add `declare module *.your-file-extension;` at the end of the file.

#### How to use assets in your app

when this project is built, assets(images/fonts) are copied in to the dist folder.\
in your app, you have to copy these assets in to the build folder (eg. `dist` folder)
of the app in order to be referenced and served correctly\
for example you can do the following in your webpack config file

```
const CopyPlugin = require('copy-webpack-plugin');

module.exports = {
    plugins: [
        new CopyPlugin({
            patterns: [
                {
                    from: path.resolve(__dirname, 'node_modules', '<your-ui-library>', 'dist', 'esm', 'images'),
                    to: path.join(__dirname, 'dist', 'images'),
                    noErrorOnMissing: true
                },
                {
                    from: path.resolve(__dirname, 'node_modules', <your-ui-library>', 'dist', 'esm', 'fonts'),
                    to: path.join(__dirname, 'dist', 'fonts'),
                    noErrorOnMissing: true
                }
            ]
        })
    ]
}
```

<h3>
    More documentation and features will follow
</h3>

<h3>
    Please note, that twinklecube is very new... there may be many hiccups.
</h3>

please be good enough to inform us about any bugs <br />
<a href="https://github.com/twinklecube/create-ui-library/issues">
https://github.com/twinklecube/create-ui-library/issues
</a>
