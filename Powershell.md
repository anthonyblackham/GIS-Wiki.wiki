Since I'm handicapped by not having linux in some environments I'm working on equivalent workflows to automate/script stuff. This brings me to powershell. 

I have a list of URLS and I want to download them incrementally.

In powershell to download one file you can do from [stackexchange](https://superuser.com/questions/25538/how-to-download-files-from-command-line-in-windows-like-wget-is-doing?noredirect=1&lq=1): 

```
(new-object System.Net.WebClient).DownloadFile('http://www.xyz.net/file.‌​txt','C:\tmp\file.tx‌​t')
```
But that's just one. lets say you want you want to batch download a bunch of URLS from a list, you'll have to write a powershell script.

You can use

```
Get-Content urls.txt
```
to print the list of your urls and then you'll need to pass that through a download loop

If running a powerscript yields:

`File F:\script.ps1 cannot be loaded because the execution of scripts is disabled on this system.`

Solution:

```
powershell -ExecutionPolicy ByPass -File script.ps1
```


