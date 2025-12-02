# jsdoc documentation



- Reference:

  - [jsdoc](https://jsdoc.app/index.html)
  - [geeksforgeeks](https://www.geeksforgeeks.org/introduction-to-jsdoc/)

- what is jsdoc?
  - It is an API documentation generator for JavaScript.

## How to setup jsdoc generator in a project

- step 1: initialize npm: `npm init -y`
- step 2: install jsdoc: `npm install -g jsdoc` or `npm install -D jsdoc`
- step 3: add the following line of code in package.json

    ```json
        "scripts" : {
          "jsdoc" : "jsdoc -c jsdoc.json"
          // others
        }
    ```

- step 4: In the root of the project create jsdoc.json file and add the following codes

    ```json
    {
      "plugins": ["plugins/markdown"],
      "recurseDepth": 10,
      "source": {
        "include": ["src"],
        "includePattern": ".js$",
        "excludePattern": "(node_modules/|docs)"
      },
      "templates": {
        "cleverLinks": true,
        "monospaceLinks": true
      },
      "opts": {
        "destination": "./jsdoc",
        "recurse": true,
        "readme": "./readme.md"
      }
    }
    ```

- step 5: Running JSDoc: `npm run jsdoc`
- step 6: a jsdoc folder will be create from where you can find index.html and open it to any browser to navigate the generated documentation
