COMING SOON
=============

Nuage long term goal is to make selfhosting easy, not hard. Everyone should be able to install their own instance and maintain it. That was the reason I created a docker image in the first place but hearing your feedbacks made me realise it wasn't enough, a lot of people aren't confident in using Docker and the approach itself fall short when it comes to install it on Android.

This release is my response to those pains, starting from today, nuage release will be given as a binary that makes it possible for everyone to use the software without having to go through an horrendous list of instructions. Before end of this year, I will be creating an automatic upgrade feature that would remove any maintenance needs and will keep your instance fully update all the time `:)`

To use this new release:
1. go on the release page
2. pick the version that match your system
3. unzip the release 
4. start nuage:
   - on a desktop: double click the executable
   - on a server:  
```
cd path/of/unzipped/release
./nuage
```

Since nuage v0.2 a few things came out:
- a brand new logo (big thank you to ssnjrthegr8)
- admin panel: you can now edit the settings in nuage straight from the interface
- hidden file: can toggle visibility using ctrl+h
- design improvement: a lot of small change to make the experience more confortable
- text editor: save before quit popup
- text editor: can pick different keybinding depending on your preferences (emacs, vim or sublime)
- automatically navigate to home path upon login for supported backend (sftp, ftp)
- bugfixes