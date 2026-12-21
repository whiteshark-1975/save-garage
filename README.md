# Whiteshark Gaming | GTA VI editor engine

Based on Save Garage by NotHGM (https://github.com/NotHGM/save-garage)

[Support NotHGM](https://savegarage.dev/support) | [Original credits](CREDITS.md) | [License](LICENSE) | [Additional terms](NOTICE)

This unofficial modified distribution is maintained by Whiteshark Gaming. NotHGM does not make, check or support this build.

## Branches

- **whiteshark-engine** contains the [Python source](engine/) used by [GTA VI Editor for DEVS](https://github.com/whiteshark-1975/GTA-VI-Editor-for-DEVS). Its starting snapshot matches the editor's [c2aff54 bundle](https://github.com/whiteshark-1975/GTA-VI-Editor-for-DEVS/tree/c2aff54/save-library/engine). The modules come from a mix of revisions. Differences from upstream include version differences.
- **main** retains the upstream snapshot from the fork date. For current official releases, visit NotHGM's repository above.

## Local check

From this repository root, run:

```sh
python -B -c "import sys; sys.path.insert(0, 'engine'); import featurelib, moddedlooks; print({k:len(v) for k,v in moddedlooks.read()['looks'].items()})"
```

The editor repository includes the UI, dependencies, sample save and smoke test. Use a copy of a decrypted save for experiments. This branch contains no user saves or console transfer app.

See the [engine changelog](CHANGELOG.md) for vehicle discovery support.
