# verilog-eglot-bender

Eglot glue for the `circt-verilog-lsp-server`, Verilog tree‑sitter modes, and Bender‑style project layouts.

## Requirements
- Emacs 29.1+
- Eglot
- CIRCT `circt-verilog-lsp-server` available on PATH (or set `veb-lsp-executable`)
- (Optional) TRAMP for remote editing

## Install
**Local checkout**
```elisp
(add-to-list 'load-path "~/verilog-eglot-bender")
(require 'verilog-eglot-bender)
```

**use-package**
```elisp
(use-package verilog-eglot-bender
  :hook ((verilog-ts-mode . veb/on-verilog-buffer)
         (verilog-mode    . veb/on-verilog-buffer))
  :custom
  (veb-filelist-name ".circt-verilog.f")
  (veb-lsp-executable "circt-verilog-lsp-server")
  (veb-debug nil))
```

## How it works
- Prefers `verilog-ts-mode` via `major-mode-remap-alist` and associates `.v`, `.sv`, and `.svh`.
- Computes a project root by first escaping vendor dirs like `working_dir/` and `.bender/`, then looking for `.git` or `project.el` roots.
- Builds an Eglot server command on the fly. If `veb-filelist-name` exists at the root, passes it as `--command-file` (TRAMP‑safe through `veb--localname`).
- Installs dynamic mappings into `eglot-server-programs` for Verilog modes.

## Customization
- `veb-filelist-name` (default: `.circt-verilog.f`)
- `veb-lsp-executable` (default: `circt-verilog-lsp-server`)
- `veb-lsp-extra-args` (list of extra CLI args)
- `veb-debug` (enable verbose logs)

## Remote editing
- On TRAMP buffers, `veb--maybe-disable-fallback-remote` sets `veb-enable-fallback` *buffer‑locally* to avoid surprising behavior.

## Tips
- If your `.circt-verilog.f` is generated, hook its generation into your build and re-run as needed; Eglot will pick it up next restart.
- Set `(setq veb-debug t)` to inspect root detection and argv.

## License
Apache-2.0 WITH LLVM-exception. See SPDX header in `verilog-eglot-bender.el`.
