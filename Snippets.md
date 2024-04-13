### Gotests template bootstrap

With lazy.nvim

```lua
{
    "aryonal/gou.nvim",
    -- dir = "~/src/aryonal/gou.nvim",
    dependencies = {
        "nvim-treesitter/nvim-treesitter",
    },
    ft = {
        "go",
    },
    build = function()
        local dir = vim.fn.expand("/path/to/gotests")
        if not vim.loop.fs_stat(dir) then
            vim.notify(vim.fn.system({
                "git",
                "clone",
                "https://github.com/cweill/gotests.git",
                "--branch=develop",
                "--depth=1",
                dir,
            }))
        end
    end,
    config = function()
        require("gou").setup({
            gotests = {
                template_dir = "/path/to/gotests/templates/testify/",
            }
        })
    end
}
```