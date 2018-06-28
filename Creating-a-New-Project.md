This is a walkthrough tutorial for building a project from scratch. We are building a Vue project using webpack-simple, https://github.com/vuejs-templates/webpack-simple.

We must first install vue-cli and initialize a project
```$ npm install -g vue-cli
$ vue init webpack-simple project-name
$ cd project-name
$ npm install
```

For this project, we are running a PHP server to send data from our database. Place your PHP file in the root directory of your project. Since we need to run a PHP server, we cannot use `npm run dev`. Thus, we must compile the .vue files then run our PHP server.

## Webpack
Ensure webpack has been installed and saved as a dependency in your package.json file. You can install webpack by:

`npm install webpack --save-dev`

## Compiling

Within your package.json file, add:
```
"scripts": {
        start: "webpack && concurrently --kill-others-on-fail \"npm run serve\" \"webpack --watch\""
    },
```
This script will recompile our project and whenever a change is made. The recompiled files are located within the `dist/` directory.

Next we must copy the index.html and php file over to `dist/`. We will be using the Copy Webpack Plugin, https://github.com/webpack-contrib/copy-webpack-plugin.

Within your index.html file, ensure the script source is set to `"/build.js"`

### Installation
`npm i -D copy-webpack-plugin`

### Webpack.config.js updates
Make sure to add:

`const CopyWebpackPlugin = require('copy-webpack-plugin')`

and 

```
const config = {
  plugins: [
    new CopyWebpackPlugin([ ...patterns ], options)
  ]
}
```

Patterns are in the form:
```
{ from: '**/*', to: 'relative/path/to/dest/' },
{ from: '**/*', to: '/absolute/path/to/dest/' }
```

## Running in Development Mode

To compile the project:

```npm start```

Within your `dist/` directory:

```php -S localhost:3000```

On your browser, view the project at localhost:3000
