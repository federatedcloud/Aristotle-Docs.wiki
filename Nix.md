# Overview

The [Nix package manager](https://nixos.org/nix/) provides reproducible environments at the system level, and intelligently re-uses hashed dependencies so that different environments need not reproduce the same packages on disk for no reason. Packages will be reproduced if any of their build parameters change, or dependencies' build parameters change, and so on. [NixOS](https://nixos.org/) provides an entire Linux OS managed by the nix package manager, and an image is currently available on the Cornell RedCloud upon request (it is not a public image), and can be used from other clouds as well if migrated. Alternatively, [Nix-enabled Docker and Singularity containers](https://github.com/federatedcloud/NixTemplates) are also available and are employed in several use cases. This allows for easier portability, but results in a slightly less pure environment in some cases. See DockerHub for a [pre-built image](https://cloud.docker.com/u/cornellcac/repository/docker/cornellcac/nix_alpine_base).

# Software Development

## Developing software that has a package (derivation) in NixPkgs

Use e.g. `nix-shell '<nixpkgs>' -A <pkgname> --pure` where `<pkgname>` is the name of the software package (attribute) in nixpkgs you are developing or hacking on. The `--pure` is optional, and may not be ideal if you want tools from your default environment available, but is recommended for final build testing.

## Pinning Packages and Using External Packages

Sometimes, you may want to pin a specific version of a package. In Nix, since the version of a package is essentially dependent on the version of nixpkgs being used, you need to specify the version of nixpkgs to be used. Note that you can even [specify multiple versions of nixpkgs](https://nixos.wiki/wiki/FAQ/Pinning_Nixpkgs) to use, if you require specific versions for multiple packages. This is also useful for bring software from other nix expression repositories, outside of nixpkgs; here is an example of the latter:

```nix
with import <nixpkgs> { };
let
  hiepkgs	= import (builtins.fetchTarball {
    name = "Haskell-IDE-Engine";
    url = https://github.com/domenkozar/hie-nix/tarball/a7ef4c4ceef1dbf46aabff68a4b9bd86d41d0886;
    # Hash obtained using `nix-prefetch-url --unpack <url>`
    sha256 = "1hx449l001jc6ijn9zxx30zr1xr2nnrv7qmhpsqwj8wp6s4zyxw8";
  }) {};
in stdenv.mkDerivation {
  name = "cow-streamer-stack";
  buildInputs = [
    #
    # Editor stuff
    #
    hiepkgs.hies
    vscode

    gmp
    haskellPackages.Stack
  ];
  shellHook = ''
    export LD_LIBRARY_PATH=${gmp}/lib:$LD_LIBRARY_PATH
  '';
}
```

This could be used to start up a Haskell environment (e.g., `nix-shell stack.nix`) with an IDE plugin (hies) pulled from an external repo.

## Updating Packages

If the code is hosted on GitHub (and possibly other git hosting sites) as a release tarball, you can use the following command (substituting the correct URL found under the repository's *Releases* page):

```
nix-prefetch-url --unpack https://github.com/${ORG_or_USER}/${REPO}/archive/vz.y.z.tar.gz   
```
### Contributing to nixpkgs

You can then update the code in the nix expression. See the [Contributing doc](https://github.com/NixOS/nixpkgs/blob/master/.github/CONTRIBUTING.md) if this is to be integrated into the nixpkgs repo.

### Testing updates

#### Updates with nix-shell

You can specify the path to your local checkout of nixpkgs before committing changes to it. For instance, if you have a `default.nix` file in the current directory for use with `nix-shell`, you can do:

```
nix-shell -I nixpkgs=/path/to/my/nixpkgs .
```

Your `default.nix` is likely unchanged, but it will use the updates in the nixpkgs repo you specified.

#### Updates with nix-env

Testing the installation of a derivation using `nix-env` requires a slightly different syntax:

```
nix-env -f /local/path/to/nixpkgs -iA mympkg 
```

For instance, 

```
nix-env -f /home/brandon/workspace/nixpkgs -iA haskellPackages.ats-pkg 
```

## Specific environments

### Haskell/GHCI

To start up GHCI with some particular packages, in this case just `UnliftIO`, do:

```
nix-shell -p 'haskellPackages.ghcWithPackages (p: with p; [ unliftio ])' --run ghci
```

Or, if you need a different version, modifty to `haskell.packages.ghc(someversion).ghcWithpackages`.


