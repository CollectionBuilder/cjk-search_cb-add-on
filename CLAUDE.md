# Notes for Claude Code

- `_plugins/cjk_index/` is a copy of the cjk_index gem (its `README.md` names the version).
  Never edit it here: fix the gem (https://github.com/nakamura196/cjk_index), then refresh the copy
  with `ruby script/vendor_jekyll.rb <this repository>` in a checkout of cjk_index (`--check` to verify).
