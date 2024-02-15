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
## <samp>Advanced example</samp>
```emacs-lisp
    (use-package lsp-mode
      :custom
      (lsp-completion-provider :none) ;; we use Corfu!
      :init
      (defun my/lsp-mode-setup-completion ()
        (setf (alist-get 'styles (alist-get 'lsp-capf completion-category-defaults))
              '(flex))) ;; Configure flex (corfu)
      :init
      ;; set prefix for lsp-command-keymap (few alternatives - "C-l", "C-c l")
      (setq lsp-keymap-prefix "C-c l")
      ;; Disable unneeded features
      (setq lsp-lens-enable nil) ;; Disable references count 
      (setq lsp-headerline-breadcrumb-enable nil) ;; Disable Header line
      (setq lsp-ui-sideline-show-code-actions nil) ;; Hide right side code actions
      (setq lsp-ui-sideline-show-hover nil) ;; Hide right hover symbols
      (setq lsp-modeline-code-actions-enable nil) ;; Disable modeline code actions
      (setq lsp-eldoc-enable-hover nil) ;; Disable eldoc (echo area info)
      (setq lsp-modeline-diagnostics-enable nil) ;; Disable Modeline diagnostic status
      (setq lsp-signature-auto-activate nil) ;; Disable Signature help you could manually request them via `lsp-signature-activate`
      (setq lsp-completion-show-detail nil) ;; Disable Completion item detail
      :hook (;; Automatic Language Modes
             (prog-mode . lsp)
             (lsp-completion-mode . my/lsp-mode-setup-completion) ;; corfu completion
             ;; if you want which-key integration
             (lsp-mode . lsp-enable-which-key-integration))
      :commands lsp)
    ;; optionally
    (use-package lsp-ui 
      :commands lsp-ui-mode)
    ;; if you are ivy user
    (use-package lsp-ivy :commands lsp-ivy-workspace-symbol)

```
## <samp>Flycheck</samp>
Modern on-the-fly syntax checking extension. Recommended for lsp-mode.
```emacs-lisp
    (use-package flycheck
      :diminish
      :init (global-flycheck-mode))

```

## <samp>Ivy and Counsel</samp>
Ivy: A completion “framework” that enhances the interface and adds special commands that provide a lot of additional behavior. <br>
Ivy-rich: Allows us to add descriptions alongside commands in M-x. <br>
Counsel: Collection of Ivy-enhanced versions of common Emacs commands. <br>

We don't use it, because it has its own completion engine on top of Emacs. <br>
Alternative to Vertico, Marginalia, Consult.

```emacs-lisp
(use-package ivy
  :bind
  (("C-c C-r" . ivy-resume) ;; Resumes the last Ivy-based completion.
   ("C-x B" . ivy-switch-buffer-other-window))
  :diminish
  :custom
  (setq ivy-use-virtual-buffers t)
  (setq ivy-count-format "(%d/%d) ")
  (setq enable-recursive-minibuffers t)
  :config
  (ivy-mode))

(use-package ivy-rich ;; This gets us descriptions in M-x.
  :init (ivy-rich-mode 1))

(use-package nerd-icons-ivy-rich ;; Adds icons to M-x.
  :init (nerd-icons-ivy-rich-mode 1))

(use-package counsel
  :diminish
  :config (counsel-mode))
```