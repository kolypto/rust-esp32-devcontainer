RUST-ESP32 Devcontainer
=======================

Devcontainer for ESP32-C3/C6/H2 development: i.e. on RISC-V architecture (XTensa not supported yet).

Includes:

* Rust
* RISC-V toolchain
* mise
* user=ubuntu
* Tools: `espflash`, `esp-generate`, `esptool`


VSCode
------

Use in your VSCode:

```js
{
    "name": "rust-esp32",
    "image": "kolypto/rust-esp32-devcontainer",
    "customizations": {
        "vscode": {
            "settings": {
                "lldb.executable": "/usr/bin/lldb",
                "files.watcherExclude": {
                    "**/target/**": true
                },
                "rust-analyzer.checkOnSave": false,
                "[rust]": {
                    "editor.defaultFormatter": "rust-lang.rust-analyzer",
                }
            },
            "extensions": [
                "rust-lang.rust-analyzer",
                "vadimcn.vscode-lldb",
                "mutantdino.resourcemonitor",
                "fill-labs.dependi",
                "tamasfe.even-better-toml",
                "yzhang.markdown-all-in-one",
                "Wokwi.wokwi-vscode"
            ]
        },
    },
    "remoteUser": "ubuntu",
    "mounts": [
        "source=/dev/,target=/dev/,type=bind",
    ],
    "runArgs": [
        "--privileged",
    ],
    "workspaceMount": "source=${localWorkspaceFolder},target=/workspace,type=bind,consistency=cached",
    "workspaceFolder": "/workspace"
}
```
