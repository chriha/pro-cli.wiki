### Use aliases

```bash
alias artisan='project artisan'
alias gulp='project gulp'
alias npm='project npm'
alias compose='project compose'
alias composer='project composer'
...
```

### Add your node scripts to npm run

Each project with npm has its `package.json`. You should add your scripts to it! So don't let your co-workers figure out eg. how to compile static files. Help by using `npm run`, these can be:

```bash
npm run dev
npm run watch
npm run production
```

### Using [Jarvis](https://github.com/zouhir/jarvis) with Laravel Mix
Install the package
```shell
project npm install -D webpack-jarvis
```

Update the Webpack config `./src/webpack.mix.js`.
```js
const Jarvis = require('webpack-jarvis');

mix.webpackConfig({
    plugins: [
        new Jarvis({
            port: 1337 // optional: set a port
        })
    ]
});
```

Run the watcher and expose the port
```shell
project compose run -p 1337:1337 -w /var/www node npm run watch
```
The Jarvis dashboard will be available at [http://localhost:1337/](http://localhost:1337/)