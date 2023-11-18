**Welcome to the kickstart.emacs wiki!**

# <samp>Alternative packages</samp>
This wiki features additional information for alternative packages.

## <samp>Lsp-mode</samp>
One alternative to Eglot is Lsp-mode. <br>
Which is prettier, has more features, supports automatic language server installation, but is slower and more bloated. <br>
If you want to use Lsp-mode don't forget to [disable unnecessary features.](https://emacs-lsp.github.io/lsp-mode/tutorials/how-to-turn-off/) <br>
Example how to setup <br>
My recommendation is Eglot!

```emacs-lisp
    (use-package lsp-mode
      :custom
      (lsp-completion-provider :none) ;; we use Corfu!
      :init
      (defun my/lsp-mode-setup-completion ()
        (setf (alist-get 'styles (alist-get 'lsp-capf completion-category-defaults))
              '(flex))) ;; Configure flex (corfu)
      ;; set prefix for lsp-command-keymap (few alternatives - "C-l", "C-c l")
      (setq lsp-keymap-prefix "C-c l")
      ;; To Disable features https://emacs-lsp.github.io/lsp-mode/tutorials/how-to-turn-off/
      :hook (;; Automatic Language Modes
             (prog-mode . lsp)
             ;; Which-key integration
             (lsp-mode . lsp-enable-which-key-integration)
             ;; Corfu
             (lsp-completion-mode . my/lsp-mode-setup-completion))
      :commands lsp)
    ;; optionally
    (use-package lsp-ui
      :commands lsp-ui-mode)
    ;; if you are ivy user
    (use-package lsp-ivy :commands lsp-ivy-workspace-symbol)
```