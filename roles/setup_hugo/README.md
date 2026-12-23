# setup_hugo

Installs pinned versions of Hugo (release `.deb`) and Dart Sass (release tarball) on x86_64 Linux, both checked against a SHA-256.

Hugo does not include Dart Sass, and a theme that sets `"transpiler" "dartsass"` needs `sass` on `PATH`. A build can seem to work without it while Hugo serves cached CSS; `hugo --ignoreCache` shows whether it really does.

Set `hugo_enabled: true` for the host. To upgrade, change the version and its checksum in `defaults/main.yml`.
