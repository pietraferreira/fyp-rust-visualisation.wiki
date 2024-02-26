Welcome to the fyp-rust-visualisation wiki!

In the `development` branch you can find the main project, as well as on the [Github Page](https://pietraferreira.github.io/fyp-rust-visualisation/).

## AI

To access the **AI** development, where we also call OpenAI to "parse", you need to checkout `pf-ai-dev`. It is also necessary for you to add your API key to a `.env` file in the source folder to be able to send requests. For these reasons, I kept it separate from the main development branhc.

## Setting Up the Project

### Clone the Repository

First, clone the repository to your local machine to get started with the project:

```bash
git clone https://github.com/pietraferreira/fyp-rust-visualisation.git
cd fyp-rust-visualisation
```

### Install Dependencies

This project relies on Tree-sitter for parsing functionalities. Depending on your development setup, you can install Tree-sitter using npm or Cargo.

#### Using npm:

```bash
npm install tree-sitter-cli
```

#### Using Cargo:

```bash
cargo install tree-sitter-cli
```

### Generate the Parser

Navigate to the parser directory and generate the parser using Tree-sitter:

```bash
cd parser
tree-sitter generate
```

### Test the Parser

You can test the parser on a single Rust file or run the entire test suite.

#### To test on a single file:

```bash
tree-sitter parse <file.rs>
```

#### To run the test suite:

```bash
tree-sitter test
```

## Running Comparison Tests

To facilitate testing, a script named `run-comparison-tests.sh` is provided. This script runs a unified testing process combining AI and Tree-sitter analyses and logs the output.

```bash
chmod +x run-comparison-tests.sh
./run-comparison-tests.sh
```

## Project Dependencies

The project requires several dependencies for its operation. Below is the `package.json` configuration outlining the project's dependencies and development dependencies.

### Dependencies:

- **body-parser**: Middleware for parsing body requests.
- **cors**: Package for enabling CORS with various options.
- **dotenv**: Loads environment variables from a `.env` file into `process.env`.
- **express**: Fast, unopinionated, minimalist web framework for Node.js.
- **openai**: The OpenAI JavaScript client for connecting to the OpenAI API.