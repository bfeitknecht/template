# template

The start of a new project. All projects have this shape, so the commands and the files are the same everywhere.

## Start

```nu
gh repo create bfeitknecht/NAME --public --template bfeitknecht/template --clone
cd NAME
direnv allow
just
```

1. Write `NAME` and one line about the project in `flake.nix` and `AGENTS.md`. Replace this `README.md`.
2. Choose where you push. The other side gets a copy from CI.

   | `origin` | Delete                                        | Secret for the copy                 |
   | -------- | --------------------------------------------- | ----------------------------------- |
   | GitHub   | `.tangled/`                                   | `KNOT_DEPLOY_KEY` in GitHub Actions |
   | Knot     | `.github/workflows/ci.yaml` and `mirror.yaml` | `GITHUB_DEPLOY_KEY` in Tangled      |

   For the knot, change the first line of `AGENTS.md` too. The keys and the other repository:
   [infra, docs/OPERATIONS.md](https://github.com/bfeitknecht/infra/blob/main/docs/OPERATIONS.md), section 6.

3. Add tools in `flake.nix`, formatters in `treefmt.toml`, build output in `.gitignore`.
4. Add the recipes that the project needs. Use these names.

## Commands

| Command                          | Meaning                                                                            |
| -------------------------------- | ---------------------------------------------------------------------------------- |
| `just`                           | list the commands                                                                  |
| `just serve`                     | run it here with live reload on <http://127.0.0.1:8080> (`--port` for another)     |
| `just build`                     | build it. `--image`: the container image, `--run`: also start the image            |
| `just generate --NAME`           | remake files that Git keeps. Without a flag it lists the choices                   |
| `just new NAME`                  | start a new piece of content                                                       |
| `just fmt`                       | format every file. `--check` only reports                                          |
| `just test`                      | run the tests                                                                      |
| `just check`                     | everything CI runs. It changes no file in Git                                      |
| `just clean`                     | remove build output, never data                                                    |
| `just install`, `just uninstall` | put it on this machine, and remove it                                              |
| `just bump --patch`              | only if a file holds the version: write the next one, date the changelog           |
| `just release --patch`           | tag the next version and push the tag. `--minor`, `--major`, `--pre rc`, `--check` |
| `just publish`                   | send content or a package to its public place                                      |
| `just admin COMMAND`             | manage the live service. Alone it lists the commands                               |

Agents run `release`, `publish` and `admin` only on request. A recipe with a leading `_` is a part of other recipes.

The Git tag is the version. No file repeats it, except when a format needs it (`Cargo.toml`, `typst.toml`).

## Copy from

| For                               | Look at                                                                                                          |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| A container image                 | `Dockerfile` and `.github/workflows/publish-image.yaml` in [polyphony](https://github.com/bfeitknecht/polyphony) |
| Python with uv                    | [finma](https://github.com/bfeitknecht/finma)                                                                    |
| Rust, `just bump` and a changelog | [apex](https://github.com/bfeitknecht/apex)                                                                      |
| A Typst package                   | [spicky](https://github.com/bfeitknecht/spicky)                                                                  |

## License

[MIT](LICENSE).
