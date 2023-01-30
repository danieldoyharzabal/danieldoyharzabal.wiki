# Welcome to Daniel's wiki!

How to copy the content of a file without show it in your screen: 

UBUNTU 22.04

`sudo apt install xclip`
`sudo apt install xsel `

edit .bashrc and add aliases

using pbcopy and pbpaste to copy or paste the file content:

`alias pbcopy='xclip -selection clipboard'`
`alias pbpaste='xclip -selection clipboard -o'`

how to use it? well..

pbcopy < file.txt

pbpaste

Also you can paste with GUI method ofcourse. 


