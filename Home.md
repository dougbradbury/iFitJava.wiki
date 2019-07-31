This Library supports the older iFit 'chirp' interface.  Read about the difference in the techonology here:
[http://www.ifit.com/iFitLive/supportIfitChirpResources.do](https://web.archive.org/web/20100528011220/http://www.ifit.com/iFitLive/supportIfitChirpResources.do)

List of [[KnownSupportedTreadmills]]

Usage:
<pre>
    Treadmill treadmill = new Treadmill();
    treadmill.set(1.5f, 1.2f);
    treadmill.setSpeed(1.5f);
    treadmill.setIncline(2.0f);
    treadmill.stop();
</pre>
note:  stop closes the audio resources.  To stop the treadmill, set the speed to 0.0