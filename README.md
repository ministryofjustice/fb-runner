# README

## Setup
Ensure you are running Node version 22.18.0 LTS. Easiest is to install [NVM](https://github.com/nvm-sh/nvm#installing-and-updating) and then:
`nvm install 22.18.0`
`nvm use 22.18.0`

To run the project locally, execute the following steps:
- Install Ruby dependencies: `bundle install`
- Compile all assets and run shakapacker: `make assets`

## Start the Rails server

The runner requires a service metadata to render the form.

Or you can bypass any metadata and start the server:

```
  SERVICE_METADATA="{ #... json service metadata }" bundle exec rails s
  
  If the JSON is stored in a file, say service_metadata.json, you can read it into the environment variable with command substitution:
  SERVICE_METADATA=$(cat service_metadata.json) bundle exec rails s
  
  If you're using jq, this is often safer if you want to ensure it's valid/compact JSON:
  SERVICE_METADATA="$(jq -c . service_metadata.json)" bundle exec rails s
```

Alternatively you can pass a service fixture that will load any fixture from
the metadata presenter fixture dir:
```
  # this will load the version.json from the metadata presenter fixture dir
  SERVICE_FIXTURE=version bundle exec rails s
```

If you need to have any autocomplete fixtures for local development you can use
set AUTOCOMPELTE_FIXTURE to be the name of your fixture file containing the JSON
representation of your items. By default this will set the contents of a fixture
file called `countries.json` which can be found in the MetadataPresenter.

```
  AUTOCOMPLETE_FIXTURE=countries bundle exec rails s
```

If you would like to go through the save and return flow locally, you can pass
in the SAVE_AND_RETURN environment variable when starting a local server.

```
  SAVE_AND_RETURN=enabled bundle exec rails s
```


- The application should run on `localhost:3000`

## Datastore integration

The runner can be run without a datastore (through the session) but
in case you want to connect with the datastore you can do via docker:

```
   make setup
```

Then `open localhost:9000` to see the runner in the browser.

## Dependabot pull request groups

Dependabot uses these groups for dependency updates:

| Ecosystem | Upgrade type | Dependency type | Pull request group |
| --- | --- | --- | --- |
| Ruby gems | Minor or patch | Production | `bundler-production-updates` |
| Ruby gems | Minor, patch or major | Development or test | `bundler-development-updates` |
| Ruby gems | Major | Production | Individual pull request |
| JavaScript packages | Minor or patch | Production (`dependencies`) | `npm-production-updates` |
| JavaScript packages | Minor, patch or major | Development (`devDependencies`) | `npm-development-updates` |
| JavaScript packages | Major | Production (`dependencies`) | Individual pull request |
| Ruby gems | Minor or patch security fix | Production | `bundler-production-security-updates` |
| Ruby gems | Minor or patch security fix | Development or test | `bundler-development-security-updates` |
| JavaScript packages | Minor or patch security fix | Production | `npm-production-security-updates` |
| JavaScript packages | Minor or patch security fix | Development | `npm-development-security-updates` |
| Ruby gems or JavaScript packages | Major security fix | Any | Individual pull request |

The security groups only cover minor and patch security fixes. Major security fixes are opened as individual pull requests.
