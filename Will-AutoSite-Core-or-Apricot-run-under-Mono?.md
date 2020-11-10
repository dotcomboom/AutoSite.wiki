No, at least not right now.

As for why, it's largely to do with directory separators. Windows uses `\` and *nix systems use `/`. I have not yet figured out the best way to remedy this, and there are... a lot of hardcoded paths in the code, which would take a long time to sift through.

In the meantime, if you're on a Python-enabled system, try [AutoSite Legacy](https://github.com/dotcomboom/AutoSite-Legacy). Note that it is not yet at feature parity.