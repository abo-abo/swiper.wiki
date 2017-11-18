In order to hide dired buffers in `ivy-switch-buffer`, you can add a function to `ivy-ignore-buffers` as follows:
```emacs-lisp
(defun ignore-dired-buffers (buf)
  (when (get-buffer buf)
    (with-current-buffer buf
      (when (eq major-mode 'dired-mode)
        t))))

(add-hook 'ivy-ignore-buffers 'ignore-dired-buffers)
```
This will hide dired buffers in the same way as buffers hidden by regexp, showing them if the search criteria matches the name of the dired buffer (and not the name of an open buffer).