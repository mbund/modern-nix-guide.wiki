# What is a flake
In Nix, we use flakes to tie together dependencies and create our own packages. Flakes take in `inputs` from outside repositories, folders, or other flakes, which we can then use in our `outputs` to define our package (or really, anything, as we will see in a moment).

## Where we're headed
Here's a minimum interesting flake: a NixOS configuration.
> ℹ️ Note\
> Every flake must be a file named `flake.nix`. You have to refer to the flake by the directory it's in.

## Inputs
Lets take a look at the following `flake.nix`.
```nix
{
  inputs = {
    my-nixpkgs = {
      url = "github:NixOS/nixpkgs";
    };

    my-flake-utils = {
      url = "github:numtide/flake-utils";
    };
  };

  outputs = { self, my-nixpkgs, my-flake-utils }: {
    # our flake outputs...
  };
}
```
`inputs` expects a set, with names we choose as to how we want to refer to them. The `url` indicates that we want to refer *directly* to the **flake reference** that we give it.

A flake reference will typically be one of the following:
- `github:USER/REPOSITORY`
- `/absolute/path`
- `./relative/path`

> ℹ️ Note\
> Every input must refer to a directory

References can refer to directories and repositories that are not flakes themselves as well, by doing the following:
```nix

```

### The registry
The best way to understand the registry is by running `nix registry list`.

Each entry maps from an *indirect* input to a **flake reference**. A flake reference can be one of the following

- 