gsyshat is the standard for variables. When creating applications based on MagicOS black 4+, you can access GSYSHAT by gathering it from the root.

```gdscript

var gsyshat = get_node("/root/gsyshat")

print("user home dir: " + gsyshat.HOME_DIR())

```