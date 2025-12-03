# vscode-snippets
A repo for snippets for use in VsCode. At first, this is for SVG.

VS Code stores user snippets here (WSL on W11):  
`/mnt/c/Users/<YourUsername>/AppData/Roaming/Code/User/snippets`  

## Link Snippets into VS Code's Snippet Folder

Example for svg.json.code-snippets   
### arrange:
`snippet_file=svg.json.code-snippets   `  
`src_dir=/mnt/d/Sandbox/git/wilbur/vscode-snippets/svg/svg     `  
`ln_target_dir=/mnt/c/Users/Wilbur/AppData/Roaming/Code/User/snippets `

### act:

`ln -s $src_dir/$snippet_file $ln_target_dir/$snippet_file`    

Repeat for each snippet_file.
For example, as part of a (WSL) setup.sh file:   

``` bash 
#!/bin/bash

REPO_DIR="$HOME/dev/vscode-snippets"
WIN_SNIPPET_DIR="/mnt/c/Users/<YourUsername>/AppData/Roaming/Code/User/snippets"

FILES=("svg.code-snippets" "css.code-snippets" "js.code-snippets")

for file in "${FILES[@]}"; do
  LINK="$WIN_SNIPPET_DIR/$file"
  TARGET="$REPO_DIR/$file"

  if [ ! -e "$LINK" ]; then
    ln -s "$TARGET" "$LINK"
    echo "Linked $file"
  else
    echo "$file already linked or exists"
  fi
done
```



