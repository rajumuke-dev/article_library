# 📰 Article Library

[![License: Apache-2.0](https://img.shields.io/github/license/rajumuke-dev/article_library)](LICENSE) [![Rails](https://img.shields.io/badge/Rails-6.0-red)](#) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md) [![Stars](https://img.shields.io/github/stars/rajumuke-dev/article_library?style=social)](https://github.com/rajumuke-dev/article_library)
[![Forks](https://img.shields.io/github/forks/rajumuke-dev/article_library)](https://github.com/rajumuke-dev/article_library/network/members)
[![Issues](https://img.shields.io/github/issues/rajumuke-dev/article_library)](https://github.com/rajumuke-dev/article_library/issues)

A small Ruby on Rails app built while learning the framework: create, read, update and delete articles (title and description).

<div align="center">

![Demo](docs/demo.gif)

<sub>Illustrative animation of the main flow (not a screen recording).</sub>

</div>

## Features
- Full CRUD for articles (`/articles`)
- Home page at `/`
- SQLite database, zero setup

## Requirements
- Ruby 2.6.3
- Node.js and Yarn
- SQLite3

## Run locally
```
bundle install
yarn install
bin/rails db:setup
bin/rails server
```
Open http://localhost:3000.

## Tests
```
bin/rails test
```

## Contributing and security
Fork, branch, and open a Pull Request; see [CONTRIBUTING.md](CONTRIBUTING.md). Report vulnerabilities privately per [SECURITY.md](SECURITY.md). Licensed under [Apache-2.0](LICENSE).

## ⭐ Star History

<a href="https://star-history.com/#rajumuke-dev/article_library&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=rajumuke-dev/article_library&type=Date&theme=dark" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=rajumuke-dev/article_library&type=Date" />
  </picture>
</a>

If you find this project useful, please ⭐ star the repo, it helps others discover it.
