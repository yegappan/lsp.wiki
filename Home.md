
Language Server Specific Configuration

## Clangd
**Language**: C/C++

**Home Page**: [https://clangd.llvm.org/](https://clangd.llvm.org/)

Sample code to add the clangd language server to the LSP plugin
```
call LspAddServer([#{filetype: ['c', 'cpp'],
                 \   path: '/usr/bin/clangd',
                 \   args: ['--background-index', '--clang-tidy']
                 \ }])
```

## Gopls
**Language**: Go

**Home Page**: [https://github.com/golang/tools/tree/master/gopls](https://github.com/golang/tools/tree/master/gopls)

Sample code to add the gopls language server to the LSP plugin
```
call LspAddServer([#{filetype: 'go',
                 \   path: '/usr/bin/gopls',
                 \   args: ['serve']
                 \ }])
```

## Deno
**Language**: Typescript/Javascript

**Home Page**: [https://deno.land](https://deno.land)

Sample code to add the deno language server to the LSP plugin
```
call LspAddServer([#{filetype: ['javascript', 'typescript'],
                 \   path: '/usr/local/bin/deno',
                 \   args: ['lsp'],
                 \   debug: v:true,
                 \   initializationOptions: {
                 \        'enable': v:true,
                 \        'lint': v:true
                 \   }
                 \ }])
```
