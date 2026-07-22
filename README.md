# bifrost-plugins

Hosting for bifrost custom plugin `.so` binaries (testing URL-based plugin loading).

Plugins must be built with the exact Go toolchain and `github.com/maximhq/bifrost/core`
version of the target bifrost binary. Current assets: built for bifrost
v2.0.0-prerelease1 (core v1.7.0, go1.26.4, linux/amd64, musl).
