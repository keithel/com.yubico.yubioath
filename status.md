Current status of the screenshot/QR code feature enable by Keith is that he
has the code added, but building the flatpak results in a flatpak that cannot
read pcscd.

See Gemini conversation here for more info:
https://gemini.google.com/app/b87639fa06fec2d6

nfsnobody/nfsnobody access on the /run/pcscd/pcscd.comm file is not the issue,
as the working published version also has these permissions.
