# Build.js
app.adaptml
<adaptml>
  <meta charset="UTF-8" language="en" theme="adaptive" />

  <app name="AdaptML App">

    <page title="Home">

      <text>Hello World!</text>

      <text>
        Welcome to Adaptive Markup Language.
      </text>

      <button id="start">
        Start
      </button>

    </page>

  </app>
</adaptml>
lexer.js
class Lexer {
  constructor(source) {
    this.source = source;
    this.position = 0;
  }

  tokenize() {
    const tokens = [];

    while (this.position < this.source.length) {
      if (this.source[this.position] === "<") {
        const end = this.source.indexOf(">", this.position);

        if (end === -1) {
          throw new Error("Invalid AdaptML tag");
        }

        const tag = this.source.slice(
          this.position,
          end + 1
        );

        tokens.push({
          type: tag.startsWith("</")
            ? "CLOSE_TAG"
            : "OPEN_TAG",
          value: tag
        });

        this.position = end + 1;
      } else {
        const end = this.source.indexOf("<", this.position);

        const text = this.source.slice(
          this.position,
          end === -1 ? this.source.length : end
        ).trim();

        if (text) {
          tokens.push({
            type: "TEXT",
            value: text
          });
        }

        this.position =
          end === -1 ? this.source.length : end;
      }
    }

    return tokens;
  }
}

module.exports = Lexer;
parser.js
class Parser {
  constructor(tokens) {
    this.tokens = tokens;
    this.position = 0;
  }

  parse() {
    const nodes = [];

    while (this.position < this.tokens.length) {
      nodes.push(this.parseElement());
    }

    return {
      type: "Root",
      children: nodes
    };
  }

  parseElement() {
    const token = this.tokens[this.position++];

    if (token.type === "TEXT") {
      return {
        type: "Text",
        value: token.value
      };
    }

    const match = token.value.match(
      /^<([a-zA-Z0-9_-]+)(.*?)\/?>$/
    );

    if (!match) {
      throw new Error(
        "Invalid tag: " + token.value
      );
    }

    const tag = match[1];
    const attributeText = match[2];

    const attributes =
      this.parseAttributes(attributeText);

    if (token.value.endsWith("/>")) {
      return {
        type: "Element",
        tag,
        attributes,
        children: []
      };
    }

    const children = [];

    while (this.position < this.tokens.length) {
      const next = this.tokens[this.position];

      if (
        next.type === "CLOSE_TAG"
      ) {
        this.position++;

        const closeMatch =
          next.value.match(
            /^<\/([a-zA-Z0-9_-]+)>$/
          );

        if (
          !closeMatch ||
          closeMatch[1] !== tag
        ) {
          throw new Error(
            `Closing tag mismatch for <${tag}>`
          );
        }

        break;
      }

      children.push(this.parseElement());
    }

    return {
      type: "Element",
      tag,
      attributes,
      children
    };
  }

  parseAttributes(text) {
    const attributes = {};

    const regex =
      /([a-zA-Z0-9_-]+)="([^"]*)"/g;

    let match;

    while (
      (match = regex.exec(text)) !== null
    ) {
      attributes[match[1]] = match[2];
    }

    return attributes;
  }
}

module.exports = Parser;
compiler.js
class Compiler {
  compile(node) {
    if (node.type === "Root") {
      return node.children
        .map(child => this.compile(child))
        .join("");
    }

    if (node.type === "Text") {
      return this.escape(node.value);
    }

    const children = node.children
      .map(child => this.compile(child))
      .join("");

    switch (node.tag) {

      case "adaptml":
        return children;

      case "meta":
        return `
<meta
  charset="${node.attributes.charset || "UTF-8"}"
  data-adapt-language="${node.attributes.language || ""}"
  data-adapt-theme="${node.attributes.theme || "adaptive"}"
>
`;

      case "app":
        return `
<div
  class="adaptml-app"
  data-app="${this.attr(node.attributes.name)}"
>
${children}
</div>
`;

      case "page":
        return `
<section
  class="adaptml-page"
  data-title="${this.attr(node.attributes.title)}"
>
${children}
</section>
`;

      case "text":
        return `<p>${children}</p>`;

      case "button":
        return `
<button
  id="${this.attr(node.attributes.id)}"
>
${children}
</button>
`;

      default:
        return `
<div data-adapt-tag="${this.attr(node.tag)}">
${children}
</div>
`;
    }
  }

  attr(value = "") {
    return this.escape(value);
  }

  escape(value) {
    return String(value)
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;");
  }
}

module.exports = Compiler;
build.js
const fs = require("fs");

const Lexer = require("./lexer");
const Parser = require("./parser");
const Compiler = require("./compiler");

const source =
  fs.readFileSync(
    "app.adaptml",
    "utf8"
  );

const lexer =
  new Lexer(source);

const tokens =
  lexer.tokenize();

const parser =
  new Parser(tokens);

const ast =
  parser.parse();

const compiler =
  new Compiler();

const body =
  compiler.compile(ast);

const html = `
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">

  <meta
    name="viewport"
    content="width=device-width,
             initial-scale=1.0"
  >

  <title>AdaptML Application</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 30px;
    }

    .adaptml-app {
      max-width: 800px;
      margin: auto;
    }

    .adaptml-page {
      padding: 20px;
    }

    button {
      padding: 10px 20px;
      cursor: pointer;
    }
  </style>
</head>

<body>

${body}

</body>
</html>
`;

fs.writeFileSync(
  "index.html",
  html
);

console.log(
  "AdaptML compiled successfully!"
);
package.json
{
  "name": "adaptml",
  "version": "1.0.0",
  "description": "Adaptive Markup Language",
  "main": "build.js",
  "scripts": {
    "build": "node build.js"
  }
}
