## Required Tools
To develop the Scigateway you will need the following tools:
- Node.js (https://nodejs.org/en/) - (LTS version at the time of writing is 20.17.0)
- NPM (comes with the node.js installation)
- An IDE for developing with JavaScript (VS Code is a good cross-platform suggestion)
- [Yarn](https://yarnpkg.com/lang/en/docs/install/)

Installation instructions are available on the sites for each tool and depend on your operating system, e.g. node can be installed as an msi on a windows machine

Note: if installing Node.js on Linux machines please read https://nodejs.org/en/download/package-manager/ as these detail how to ensure you are able to get the most recent version of Node.js on your machine, rather than an old version in the default package.

## Helpful tools

- React Dev Tools extension: [Chrome](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en) [Firefox](https://addons.mozilla.org/en-GB/firefox/addon/react-devtools/)
- Redux Dev Tools extension: http://extension.remotedev.io/
- Useful VSCode extensions:
  - JavaScript development:
    - [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) - displays eslint errors in the editor
    - [npm Intellisense](https://marketplace.visualstudio.com/items?itemName=christian-kohler.npm-intellisense) - autocompletes npm import statements
    - [npm](https://marketplace.visualstudio.com/items?itemName=eg2.vscode-npm-script) - validates that dependencies are installed and adds NPM commands to command pallete
    - [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) - can format files using Prettier - I have it set to format on save ;)
  - Git:
    - [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) - enhances VSCode git support
  - General:
    - [Code Coverage](https://marketplace.visualstudio.com/items?itemName=markis.code-coverage) - highlights uncovered lines of code in the editor
- Useful [Atom](https://atom.io/) extensions:
  - General:
    - [highlight-selected](https://github.com/richrace/highlight-selected) - highlights the current selected word across the rest of the page
    - [file-icons](https://github.com/file-icons/atom) - adds more file icons to make the file tree view easier to use
    - [atom-ide-ui](https://github.com/facebookarchive/atom-ide-ui) - autocomplete, goto definition, hover-to-reveal, and more...
    - [lcov-info](https://github.com/jacogr/atom-lcov-info) - highlights uncovered lines of code in the editor
  - React development:
    - [ide-typescript](https://github.com/atom/ide-typescript) - extra TypeScript support for atom-ide-ui including errors and warnings 
    - [prettier-atom](https://github.com/prettier/prettier-atom) - can format files using Prettier
    - [react](https://github.com/orktes/atom-react) - React support for Atom (e.g. syntax highlighting and auto-indentation)
    - [language-typescript-react](https://github.com/deankevorkian/language-typescript-react) - there are some issues with the existing grammar so you may or may not need this