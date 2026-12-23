After you clone this repo be sure to install hugo and goland

`$ sudo apt install hugo golang -y`

Also pull missing submodules

`$ git submodule update --init --recursive`

Userful aliases

- Run the server

`alias hs='hugo server --noHTTPCache --disableFastRender'`

- Build the static site

`alias hsb='hugo --gc --minify'`
