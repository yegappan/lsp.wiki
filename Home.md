
Language Server Specific Configuration

## Clangd
**Language**: C/C++

**Home Page**: [https://clangd.llvm.org/](https://clangd.llvm.org/)

Sample code to add the clangd language server to the LSP plugin
```
call LspAddServer([#{name: 'clangd',
                 \   filetype: ['c', 'cpp'],
                 \   path: '/usr/bin/clangd',
                 \   args: ['--background-index', '--clang-tidy']
                 \ }])
```

## Deno
**Language**: Typescript/Javascript

**Home Page**: [https://deno.land](https://deno.land)

Sample code to add the deno language server to the LSP plugin
```
call LspAddServer([#{name: 'deno',
                 \   filetype: ['javascript', 'typescript'],
                 \   path: '/usr/local/bin/deno',
                 \   args: ['lsp'],
                 \   debug: v:true,
                 \   initializationOptions: #{
                 \        enable: v:true,
                 \        lint: v:true
                 \   }
                 \ }])
```

## Gopls
**Language**: Go

**Home Page**: [https://github.com/golang/tools/tree/master/gopls](https://github.com/golang/tools/tree/master/gopls)

Sample code to add the gopls language server to the LSP plugin
```
call LspAddServer([#{name: 'gopls',
                 \   filetype: 'go',
                 \   path: '/usr/bin/gopls',
                 \   args: ['serve']
                 \ }])
```

## Perl Navigator
**Language**: Perl

**Home Page**: [https://github.com/bscan/PerlNavigator](https://github.com/bscan/PerlNavigator)

Sample code to add the Perl Navigator language server to the LSP plugin
```
call LspAddServer([#{name: 'perlnavigator',
                 \   filetype: ['perl'],
                 \   path: '/usr/bin/node',
                 \   args: ['/home/PerlNavigator/server/out/server.js', '--stdio']
                 \ }])
```

## Pylsp
**Language**: Python

**Home Page**: [https://github.com/python-lsp/python-lsp-server](https://github.com/python-lsp/python-lsp-server)

Sample code to add the pylsp language server to the LSP plugin
```
call LspAddServer([#{name: 'pylsp',
                 \   filetype: 'python',
                 \   path: '/usr/local/bin/pylsp',
                 \   args: []
                 \ }])
```

## Rust-analyzer
**Language**: Rust

**Home Page**: [https://rust-analyzer.github.io/](https://rust-analyzer.github.io/)

Sample code to add the rust-analyzer language server to the LSP plugin
```
call LspAddServer([#{name: 'rustanalyzer',
                 \   filetype: ['rust'],
                 \   path: '/usr/bin/rust-analyzer-x86_64-unknown-linux-gnu',
                 \   args: [],
                 \   syncInit: v:true
                 \ }])
```

## Vimscript
**Language**: Vimscript

**Home Page**: [https://github.com/iamcco/vim-language-server](https://github.com/iamcco/vim-language-server)

Sample code to add the Vimscript language server to the LSP plugin
```
call LspAddServer([#{name: 'vimls',
                 \   filetype: 'vim',
                 \   path: '/usr/bin/vim-language-server',
                 \   args: ['--stdio']
                 \ }])
```
