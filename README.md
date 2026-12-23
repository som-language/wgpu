# wgpu

A GPU to draw and work things out on, with wgpu: shaders and kernels are som closures, compiled to WGSL while compiling.

A package for [som](https://github.com/Somfic/som). Name it in your `@package.som`:

```som
Package { name: "game", uses: [git("github.com/som-language/wgpu", "main")] }
```

Then `use wgpu`. The doc at the top of `wgpu.som` has an example.

It needs wgpu-native installed: `brew install wgpu-native`.
