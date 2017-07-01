Plugins are crucial for mako to be a useful tool, so a lot of effort has been put in exclusively to ensure that plugin authors have as much power as possible, while also keeping the API expressive and easy to use. This guide is intended to introduce concepts relevant to plugin authors, especially around giving the information you will need to write the best plugin possible. (and how to share with the world!)

# What is a plugin?

In mako, a plugin is an npm module that leverages 1 or more [[hooks|Hooks]] to provide some specific feature to a build. Since just about everything in mako needs to be defined via a plugin, there are many use cases that will need to be covered.

The [makojs organization](https://github.com/makojs) is home to many plugins already, many dedicated to the most common use-cases. Check here first before writing a plugin of your own, or simply refer to them for examples on how to write plugins of your own. There should be a good amount of diversity, but feel free to reach out with an [issue](https://github.com/makojs/core/issues) if you have more questions.

In addition to individual plugins, you can also compose plugin bundles. These are collections of multiple plugins in one package, usually to cleanly encapsulate a specific build process or workflow. A good example of this concept is [mako-browser](https://github.com/makojs/browser), which specifically deals with front-end builds.

# What can plugins do?

In short, just about anything. But to answer that question more pragmatically, here are some specific use-cases:

 - Reading files from the [local filesystem](https://github.com/makojs/babel)
 - Using a JS transpiler (eg: coffeescript, typescript, [babel](https://github.com/makojs/babel), etc)
 - Using a CSS preprocessor (eg: less, sass, [cssnext](https://github.com/makojs/cssnext), etc)
 - Minifying code (eg: [uglify](https://github.com/makojs/uglify), [cssnano](https://github.com/makojs/cssnano), etc)
 - Compressing files (eg: [gzip](https://github.com/makojs/gzip), snappy, deflate, etc)
 - Image optimization
 - Writing files to the [local filesystem](https://github.com/makojs/write)

All plugins have full access to the [[dependency/build tree|The Tree]], which allows them to do powerful things like define dependencies, inject additional files (such as runtimes and polyfills), collapse dependency trees according to specific rules and much more. If you have an idea for a plugin, but aren't sure where to start, feel free to reach out to us with an [issue](https://github.com/makojs/core/issues).

# How should a plugin be structured?

The best way to structure your plugin will be to export a function that accepts some configuration from an end-user which returns a function that will be passed to mako directly. To your users, it will look like this:

```js
runner.use(plugin({ config: true }));
```

This pattern is likely pretty familiar to anyone who's ever used [Metalsmith](http://metalsmith.io/), [Express](http://expressjs.com/) and similar libraries throughout the Node community. To accomplish this, you'll write a module that looks like this:

```js
module.exports = function (options) {
  return function (mako) {
    // register hooks here
  };
};
```

# How do hooks work?

To register any [[hook handlers|Hooks]], you need 2 things:

1. At least 1 file extension that your handler will apply to (there are no wildcards)
2. A handler function (sync, callbacks, promises and generators are all supported)

Here is a simple "read" handler that reads a `.txt` files into memory:

```js
mako.read('txt', function buffer (file, build, done) {
  fs.readFile(file.path, function (err, buf) {
    if (err) return done(err)
    file.contents = buf
    done()
  })
})
```

## File extensions

An intentional decision within mako is to require all hook handlers to be registered for specific file extensions, without wildcards. There are 2 main reasons for this:

1. This is to prevent clobbering between different plugins. It is _very_ likely that your workflow will handle different file types very differently. For example, you may read JS/CSS into memory, but only copy images/fonts on disk.
1. In many build systems, a plugin's first job is usually to check the file type to know whether or not to proceed. This just preempts that boilerplate, making the decision a declarative one, rather than imperative.

Registering hooks are cheap in mako, so plugin authors are free to use the same handler function for many file types if the situation calls for it. Instead of using a single string during registration, you can pass an array of multiple types:

```js
mako.read([ 'js', 'json' ], ...)
```

Many plugins will use a dynamic list of extensions. The best way to do this is via configuration in your plugin. Also, the hook registration methods accept an array of extensions, and it will be flattened internally, so don't feel the need to do that yourself. (check out [mako-css](https://github.com/makojs/css) for an example of custom file extensions in practice)

# Best Practices

When it comes to exposing complexity, mako will always be in favor of putting more responsibility on plugin authors, rather than users. When a user installs a plugin, it should require little to no configuration to do it's job. In general, the focused and composable nature of plugins should keep complexity down for plugin authors too, but even still things can go wrong.

## Name every hook handler!

Rather than using anonymous functions for your hook handlers, you should assign names to every single one of them:

```js
mako.read('txt', function myPlugin () {
  // do stuff
})
```

Internally, this name will get you a number of benefits for free: 
 - this allows easier debugging by making stack traces easier to follow
 - it will be displayed when debug output is turned on
 - mako tracks the time spent by each plugin, so giving it names makes the output easier to grok

## Include debug output

It is highly recommended that you use [debug](https://github.com/visionmedia/debug) to add free debugging output to your plugin. Use your plugin name as the namespace, such as `mako-stat`. (ie: `var debug = require('debug')('mako-stat')`) Check out the core plugins, as they are all examples of doing this in practice.

# Publishing your plugin

To make your plugin easier to use and find, there are a number of easy things you can do:

 - Use a `mako-` prefix in your module name (not required, but it is a nice convention)
 - Add the following `keywords` to your `package.json`: "mako-plugin"
    - If you are writing up a bundle of plugins, add "mako-plugin-bundle" as well
 - Try and structure your README similarly to the core plugins
    - Include a list of effects your plugin has in a "Purpose" section
    - Also make sure to indicate any expectations/assumptions your plugin might make (eg: `file.sourceMap` should be set)
    - Include documentation on the configuration your plugin accepts in an "API" section