# Should I Install a Codec Pack?

There's a lot of debates as to whether codec packs such as K-Lite Codec Pack should be installed. Here's my take on this.

If you use Windows Media Player or the Natural Grounding Player's internal player, you will need a codec pack to support certain video formats such as WebM.

If you use MPC-HC, in theory it shouldn't need the codec pack, but in practice I found the video playback performance to be better with the codec pack while it was lagging without. When using SVP, CPU usage is precious.

If you do want to install a codec pack, I recommend [K-Lite Codec Pack Basic](http://www.codecguide.com/download_kl.htm). The standard version includes MPC-HC and madVR which I instead recommend installing through [Smooth Video Project](http://svp-team.com/) so install the Basic version to avoid installing those in double. I never had any issues with K-Lite Codec Pack while other packs weren't always working.

If you install the codec pack after SVP, there will be a conflict with ffdshow that will cause SVP to fail. The solution is to download the [ffdshow version available on SVP's download page](http://svp-team.com/wiki/Download) and install it manually to replace the one installed by the codec pack.

Warning: Lately, the Mirror 1 on Codec Guide leads to a website that includes spywares with the installation. It first download a small installer that is less than 1MB, and that software then downloads the full 12MB package while installing nasty viruses along the way. If you do want to install the codec pack, select the Basic version and make sure the file you download is the full installer which takes about 12MB. [Mirror 2](http://www.download.hr/download-k-lite-codec-pack-basic.html) looks fine.

Some people argue that it installs many codecs you don't need that can cause problems, but personally I didn't have that issue. The spywares that are included in certain download locations, however, are a more serious problem, but you can avoid that by downloading from the right source. The problem isn't with K-Lite Codec Pack itself but with some websites hosting it. If you did catch a virus by installing from the wrong source (I did and got nasty viruses), [MalawareBytes](https://www.malwarebytes.org/) does a good job at cleaning it up.

So, whether to install a codec pack is up to you, and the most important question is: do you need it? If you're having problems playing certain video or audio formats, then it will be useful. It will also display thumbnail pictures for video types that aren't natively supported by Windows. I tried running for a while without a codec pack and I could still play the videos without problems. However, the performance was better with the codec pack so I eventually installed it back.

** IN ANY CASES, BE CAREFUL TO NOT INSTALL VIRUSES WITH IT **