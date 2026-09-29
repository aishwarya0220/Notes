# npm commands

- npm ci vs npm i

    Essentially, npm install reads package.json to create a list of dependencies and uses package-lock.json to inform which versions of these dependencies to install. If a dependency is not in package-lock.json it will be added by npm install.

    npm ci (also known as Clean Install) is meant to be used in automated environments — such as test platforms, continuous integration, and deployment — or, any situation where you want to make sure you're doing a clean install of your dependencies.

    It installs dependencies directly from package-lock.json and uses package.json only to validate that there are no mismatched versions. If any dependencies are missing or have incompatible versions, it will throw an error.

    If dependencies in the package lock do not match those in package.json, npm ci will exit with an error, instead of updating the package lock.
    npm ci can only install entire projects at a time: individual dependencies cannot be added with this command.
    If a node_modules is already present, it will be automatically removed before npm ci begins its install.
    It will never write to package.json or any of the package-locks: installs are essentially frozen.