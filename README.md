# embplot-module

Native OpenWrt LuCI module for EmbPlot, a lightweight,
dependency-free SVG plotting library.

This project adapts [EmbPlot](https://github.com/Reinerost/embplot)
to the native LuCI JavaScript module system.

## Features

- Native integration with LuCI's module loader.
- Automatic stylesheet loading.
- Full compatibility with the standalone EmbPlot API.
- Reusable plotting module for LuCI applications.
- No external JavaScript dependencies.

## Package

The module is packaged as `luci-lib-embplot`.

## Usage

    'require embplot as plot';

    plot.render(target, data, options);

For detailed API documentation, see the
[EmbPlot API](https://github.com/Reinerost/embplot/blob/main/API.md).

## Status

Work in progress.

The module also supports the migration of `luci-app-statistics`
from RRDtool-generated PNG graphs to client-side SVG plots.

## Author

Reiner Ost

## License

Copyright (C) 2026 Reiner Ost

Apache License 2.0.
