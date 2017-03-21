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