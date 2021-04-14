There are some issues with piping eg. `nexss https://somewebsite > mywebsite.html` or `nexss https://someweb | Write`

Fix:

```sh
$OutputEncoding = [Console]::OutputEncoding = [Text.UTF8Encoding]::UTF8
```