Example:

```lisp
(setq ivy-format-function 'eh-ivy-format-function)

(defun eh-ivy-format-function (cands)
  (let ((i -1))
    (mapconcat
     (lambda (s)
       (concat (if (eq (cl-incf i) ivy--index)
                   "> "
                 "  ")
               s))
     cands "\n")))

```

Looks like:

```
100 Find file: ~/
  file1
  file2
> file3
  file4

```