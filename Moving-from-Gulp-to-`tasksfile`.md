# Moving from Gulp to `tasksfile`

Many Gulp plugins are wrappers around libraries or binaries that provide the actual service. This gulp-specific wrapper layers multiplies the complexities of your plugins and as you've likely experienced creates additional surface area for bugs.

With `tasksfile` this layer of complexity is stripped away, as you call standard JavaScript libraries or CLI apps directly. Many build tools are already available as CLI apps due the popularity and simplicity of using `npm scripts` and other build tools.

## Performance note

Normally when Gulp runs tasks concurrently, it's still only using one CPU core, when modern laptops have more than one core. By contrast, the `tasksfile` approach of calling external binaries means spawning child processes that can put additional threads to use. Results will vary, but you may find that using `tasksfile` results in faster builds.

## Replacing gulp.series, gulp.parallel and runSequence

With `tasksfile` there are no additional methods or techniques to learn to get code to run in series or parallel.

If you want to run code in series, you can make multiple synchronous calls to `sh()`, which is the default:

```javascript
      sh('some-command')
      sh('some-other-command')
```

You can also just use `await` to wait for a promise to return.

To run tasks in parallel, just use Promise-based approaches, like [Bluebird's Promise.all()](http://bluebirdjs.com/docs/api/promise.all.html) that you may already be doing. Calling `sh(..., {async:true})` returns a promise, so it's easy to incorporate into these designs as well. 

Complex arrangements of mixing and matching serial and parallel are still done the same the way as you would with Promises. For example, run three tasks in parallel before finishing with a final task run in serial:

```javascript
const buildJs = async () => {
  await Promise.all([
    firstJs(),
    secondJs(),
    thirdJs(),
  ])
  await finalJs()
}
```

## Replacing `gulp.watch`

Gulp 4 uses the excellent `chokidar` for file watching. There is a [chokidar-cli](https://www.npmjs.com/package/chokidar) package which is easy to incorporate with `tasksfile`.

You can make your own `watch` function for `tasksfile` using Chokidar in just a few lines of code:

```javascript
// Given a string of space-separated globs relative to srcDir (or absolute)
// Quote your globs so they are pased to chokidar for expansion.
// Run a command given as string, then notify
// Example command is `task buildThing`
const watch = (glob, cmd) =>{
  return sh(`chokidar ${glob} -c "(cd ${projectRoot}; ${cmd} && run notifyOnReload)"`, {
    cwd: srcDir,
    async: true
  })
}
```

That example above assumes `projectRoot` and `srcDir` are defined at the top of the file. A `notifyOnReload` function could  also be use a one-liner using `node-nodifier`:

```javascript
const notifyOnReload = () => notifier.notify('Files Reloaded!')
```

Here's an example of watching SVG files for changing, and rebuilding them if any change:

```javascript
const svgGlob ='"img/**/*.svg" "customer/*/img/**/*.svg"'
const watchSVG = () => watch(svgGlob, "run buildSVG")
```

Provide your own `buildSVG` function as it suits your needs.

## Code organization and re-use

In Gulp 4, if you want to define and share a set of non-trival tasks, you are encouraged to a [custom registry with Undertaker](https://github.com/gulpjs/undertaker-registry). With `tasksfile`, there's nothing new to learn or do. `tasksfile` files are just modules that export functions. You can export and import methods as you would with normal JavaScript code, without learning an additional approach to share code. 

## tasksfile replacements for Gulp plugins

Here is a list of Gulp plugins and possible replacements for them when switching to tasksfile.

| Gulp Plugin   |  RunJs Replacement   |
|----------|:-------------|
  | gulp-angular-templatecache | angular-template-cache                          | 
  | gulp-changed               | rsync<br>Installed by default on Linux and Mac. | 
  | gulp-concat                | ncat                                            | 
  | gulp-debug                 | Not needed.                                     | 
  | gulp-exit                  | Not needed.                                     | 
  | gulp-help                  | Help is bult in.                                | 
  | gulp-if                    | Uh, just use `if`.                              | 
  | gulp-less                  | less                                            |  
  | gulp-livereload            | livereload                                      | 
  | gulp-mocha                 | mocha                                           | 
  | gulp-newer                 | rsync                                           | 
  | gulp-ng-annotate           | ng-annotate                                     | 
  | gulp-nodemon               | nodemon                                         | 
  | gulp-notify                | node-notifier or node-notifier-cli              | 
  | gulp-rename                | rename or renamer                               | 
  | gulp-rsync                 | rsync                                           |
  | gulp-sourcemaps            | source-map, convert-source-maps                 |
  | gulp-spawn-mocha           | mocha                                           |
  | gulp-svgmin                |                                                 |  
  | gulp-svgstore              | svgstore-cli                                    |  
  | gulp-templatecache         | angular-template-cache                          | 
  | gulp-uglify                | uglify                                          |
  | gulp-useref                | useref-cli                                      |
  | gulp-util                  | Not needed.                                     |