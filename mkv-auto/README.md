# mkv-auto

This image clones the upstream `philiptn/mkv-auto` project at the branch or tag in `VERSION`, initializes submodules, and installs its prerequisites into Ubuntu. The pinned v1.0.3 release matches the prerequisite script and configuration used by this image. The repository's `config.ini` is installed as upstream's `user.ini`.

The upstream entrypoint is retained:

```sh
docker run --rm -v "$PWD/media:/media" davidcollom/mkv-auto:v1.0.3
```

Inspect and adjust `config.ini` before building. Mount source/output media at paths expected by that configuration, and test against disposable files first because automated media processing can rename or replace content.
