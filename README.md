<img width="100%" src="https://github.com/Flagsmith/flagsmith/raw/main/static-files/hero.png"/>

# Flagsmith Javascript Client

[![npm version](https://badge.fury.io/js/@flagsmith/flagsmith.svg)](https://badge.fury.io/js/@flagsmith/flagsmith)
[![](https://data.jsdelivr.com/v1/package/npm/@flagsmith/flagsmith/badge)](https://www.jsdelivr.com/package/npm/@flagsmith/flagsmith)

The SDK clients for web and React Native for [https://www.flagsmith.com/](https://www.flagsmith.com/). Flagsmith allows you to manage feature flags and remote config across multiple projects, environments and organisations.

## Packages

| Package | Description |
|---------|-------------|
| [@flagsmith/flagsmith](https://www.npmjs.com/package/@flagsmith/flagsmith) | Web and SSR SDK |
| [@flagsmith/react-native](https://www.npmjs.com/package/@flagsmith/react-native) | React Native SDK |

## Installation

```bash
# For web/SSR
npm install @flagsmith/flagsmith

# For React Native
npm install @flagsmith/react-native
```

## Adding to your project

For full documentation visit [https://docs.flagsmith.com/clients/javascript/](https://docs.flagsmith.com/clients/javascript/)

## Experimentation: recording exposures

Reading a flag value is not the same as recording an experiment exposure.
Only the experimentation APIs below emit a `$flag_exposure` event; the
plain flag-reading APIs never do, even when the flag belongs to a running
experiment. If every code path reads the variant with `getValue()`, the
experiment will record no exposures at all.

| API | Records `$flag_exposure`? |
|-----|---------------------------|
| `getExperimentFlag(name)` | Yes — when events are enabled, the flag was loaded from the server and is enabled, an identity is set, and that identity is enrolled in the flag's experiment |
| `trackExposureEvent(name)` | Yes — records an exposure explicitly when events are enabled and an identity resolves (via `identify()` or `opts.identifier`) |
| `useExperiment(name)` (React) | Yes — when events are enabled, the flag was loaded from the server and is enabled, and the identity is enrolled in its experiment |
| `getValue(name)`, `hasFeature(name)`, `getAllFlags()` | No — these only read the current flag state |
| `useFlags(...)` (React) | No — this only reads the current flag state |

So, for an experiment, read the variant through `getExperimentFlag()`
(or `useExperiment()` in React) on every code path that shows the variant
to the user — including mobile-only or otherwise separate code paths:

```js
// Records a $flag_exposure event (if the identified user is enrolled):
const flag = flagsmith.getExperimentFlag('checkout_cta');
const variant = flag?.variant;

// Does NOT record an exposure — fine for plain feature flags and
// remote config, but an experiment read this way gets no exposures:
const value = flagsmith.getValue('checkout_cta');
```

To record an exposure with `getExperimentFlag()` or `useExperiment()`,
the events pipeline must be enabled (`enableEvents: true` in `init`),
the flag must have been loaded from the server (not from cache or
defaults) and be enabled, and the evaluation context must have an
identified user (see `identify()`); without those, these APIs return
the flag but record nothing. `trackExposureEvent()` can also use an
explicit `opts.identifier` without calling `identify()`.

> Note: the experimentation APIs above are currently marked
> `@experimental` in the type definitions and may change without
> notice.

## Contributing

Please read [CONTRIBUTING.md](https://gist.github.com/kyle-ssg/c36a03aebe492e45cbd3eefb21cb0486) for details on our code of conduct, and the process for submitting pull requests to us.

### Development

1. Install Node >= v14.4
1. Clone the repo
1. Install dependencies: `npm install`
1. Generate files: `npm run build`
1. Make your code changes
1. Ensure the project builds with `npm run build` and all tests are passing with `npm run test` before submitting a pull request

## Getting Help

If you encounter a bug or feature request we would like to hear about it. Before you submit an issue please search existing issues in order to prevent duplicates. 

## Get in touch

If you have any questions about our projects you can email <a href="mailto:support@flagsmith.com">support@flagsmith.com</a>.

## Useful links

[Website](https://www.flagsmith.com/)

[Documentation](https://docs.flagsmith.com/)
