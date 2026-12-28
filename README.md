# Terminal word counter

Check the length of a line of text from the command line.

[![CI](https://github.com/Sohail-AI-Architect/cli_word_counter/actions/workflows/ci.yml/badge.svg)](https://github.com/Sohail-AI-Architect/cli_word_counter/actions/workflows/ci.yml) ![TypeScript](https://img.shields.io/badge/TypeScript-155e75?style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-374151?style=flat-square) ![License](https://img.shields.io/badge/license-MIT-166534)

[Check runs](https://github.com/Sohail-AI-Architect/cli_word_counter/actions) · [Report an issue](https://github.com/Sohail-AI-Architect/cli_word_counter/issues)

## How it works

The prompt captures a sentence and the script computes its counts locally.

## Run locally

Use Node.js 24 and npm.

~~~sh
git clone https://github.com/Sohail-AI-Architect/cli_word_counter.git
cd cli_word_counter
npm ci --ignore-scripts
node index.js
~~~

Try a three-word sentence and compare the result with the same text using repeated spaces.

No environment keys are required for this example.

## Verify changes

~~~sh
npm ci --ignore-scripts
node --check index.js
~~~

## Attribution

The package credits Syeda Shanzay as the author.
