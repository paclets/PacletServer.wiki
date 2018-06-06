<a id="contributing" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

# Contributing

All contributions to the paclet server are welcome. All we ask is that you properly use Mathematica's paclet mechanism. The  [Paclets](Paclets.md)  page has more info.

You can contribute in any of three ways, depending on how much you'd like to do.

<a id="single-contribution" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Single Contribution

If you have a small paclet file that you don't necessarily want to update often you can manually submit is via the  [Issues page](https://github.com/paclets/PacletServer/issues) . You can simply  [attach the paclet](https://blog.github.com/2015-09-25-attach-files-to-comments/)  with the .zip extension to an issue. The extension will be changed back to .paclet before the paclet enters the review queue.

To do this: 

* Go to the  [issues page](https://github.com/paclets/PacletServer/issues)

* Create a  [new issue](https://github.com/paclets/PacletServer/issues/new)  and copy in your paclet file (as a .zip file)

 [![contributing-1514536702581141386]({filename}/img/contributing-1514536702581141386.png)](https://github.com/paclets/PacletServer/issues/new)

A maintainer will handle the rest and close the issue once the paclet is merged in.

<a id="updating-paclet" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Updating Paclet

If you want to contribute a paclet that can be updated as you change it you can do so via an issue as well. If you go this route you'll need to provide a URL to update from. Happily that URL can simply be a link to a GitHub repo and the code with do the rest.

The way you'll do this is:

* Create a  [new issue](https://github.com/paclets/PacletServer/issues/new)  and provide the details for your paclet:

 ![contributing-4614398490955422427]({filename}/img/contributing-4614398490955422427.png)

A maintainer will add your info to the  [IncludedPaclets file](https://github.com/paclets/PacletServer/blob/master/ReviewQueue/IncludedPaclets.wl)  and then in a future build it will be downloaded and merged in.

You can also specify how often your want your paclet to be updated. The current valid specifications are, once, always, or some  *minimum*  time spec for updates. The default is once and you can always request an update via the issue that you started to register your paclet.

<a id="forkpull" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Fork-Pull

This is the best way to make large-scale changes to the server. There are three steps to this:

* Create a fork of the repository in your GitHub account:

 ![contributing-1938869243669002660]({filename}/img/contributing-1938869243669002660.png)

* Clone this fork locally:

 ![contributing-3602680150337386159]({filename}/img/contributing-3602680150337386159.png) 

Alternately, instead of cloning locally, you can make changes via the GitHub web interface:

 ![contributing-9114048340917843819]({filename}/img/contributing-9114048340917843819.png)

* Add your paclets to the   ```ReviewQueue```  folder and submit a pull request:

 ![contributing-535681948188610017]({filename}/img/contributing-535681948188610017.png)

<a id="via-interface-paclet" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Via Interface Paclet

There is a helper paclet on the server to make this process easier. You can use it to register paclets or to fork, clone, add paclets, and submit pull requests. You can get the  [PublicPacletServer paclet](https://paclets.github.io/PacletServer/publicpacletserver.html)  on the paclet server.

More instructions can be found on the  [Interface Paclet page](InterfacePaclet.md) .