# Setup

You will need node.js (version 4 or 6, with npm 3 would do) and then

```sh
git clone https://github.com/zeropaper/visual-fiha.git
cd visual-fiha
git checkout dev # assuming you want the possibly very broken version
npm i
```

# Development server

Will rebuild and reload page automatically.  
**TODO:** For now, the web worker is not using webpack (__I__ bug on `[worker-loader](https://webpack.js.org/loaders/worker-loader/)`).

```sh
npm run dev
```

## Test authoriting

The actual setup is using require1k and runs statically (you may not even need a server, never tried).

But it might come handy to use livereload.  
To do so:

If needed, install livereload (globaly).

```sh
npm i -g livereload
```

And run it on the test folder.

```sh
liverload test/
```
Appreciate the comfort of your favorite text editor.

# Build

```sh
npm run build
```
