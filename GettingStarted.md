# Getting Started

## Step 1: Build your project
In order to be documented, your project(s) need to exist as compiled `.dll` files. \
If inline documentation is to be included, the compiler must have emitted `.xml` files corresponding to the respective assemblies as well. \
**For the generation process to succeed, it is imperative that all documented assemblies remain in the build output folder.** Or at least in the same folder as the other `.dll` files that were emitted by the compiler as references/dependencies. Otherwise the Generator will not be able to find those.

## Step 2: Create templates
Before documentation can be generated, a foundation upon which to create it is required. \
In other words, you need to write [template](./Templates) files, which the Documentation Generator can use as a basis for its output. \
See [here](./Examples/Templates) for example templates.

## Step 3 (optional): Create a link repository
Link repositories match web documentation links to type members. Creating one or multiple up-front and passing them to the Documentation Generator prevents having to manually input links repeatedly and allows for automated continuous integration.

## Step 4: Set up Generation Settings
To let the Generator know the locations of the source assemblies, source documentation and link repositories, as well as fine-tune lots of other behavioral properties, a Generation Settings file is required. \
Its contents are explained [here](./GenerationSettings).

## Step 5: Hit the button
After all of the above has been set up, you are not ready to generate documentation. \
Currently the most convenient option for that is to use the CLI, as described in the `README.md` of this repository.