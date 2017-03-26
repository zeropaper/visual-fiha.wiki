# Setup

You will need node.js (version 4 or 6, with npm 3 would do) and then

```sh
git clone https://github.com/zeropaper/visual-fiha.git
cd visual-fiha
git checkout dev # assuming you want the possibly very broken version
npm i
```

# Development server

Will rebuild and reload page as well as running karma tests automatically.  

```sh
npm run run:dev
```

## Test authoriting

In order to speed up karma tests, you can use the `KARMA_PATTERN` environment variable like this:

```sh
KARMA_PATTERN=**/region-view-spec.js npm run run:dev
```

# Build

```sh
npm run build
```

# Key concepts

If you have some _uh-oh_ or _mmmh_ moments while reading the documentation or the code,
you might want to read the [Ampersand.js](https://ampersandjs.com) documentation.


## Architecture

### [[Controller|Controller]]

### [[Worker|Worker]]

### [[Screen|Screen]]