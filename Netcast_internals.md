Netcast apps can be implemented with various techniques. There currently
exists webbrowser based apps, Adobe Flash based ones as well as Yahoo
Widgets. So different applications are executed by different execution
engines. Browser based apps are executed by LG's own webkit based
browser as where Flash based ones are executed by Adobe Stagecraft
engine (embedded version of Adobe's Flash player) as where Yahoo Widgets
are executed by YWE (Yahoo Widgets Engine).

Because of this the Netcast framwork has to know how an application must
be executed and additionally it must be differentiate between
configurations for different countries.

The whole Netcast system is configured by the following configuration
files:

# config.xml

This file does basic configuration of ALL Netcast applications available
and defines applications that are availabe for a specific country. It
defines the execution engines (<exec_engine>) and configures the
parameter that must be passed to this engine to execute an application
(<exec_app>).

`.`
`.`
<item id="facebook" type="browser" use_magic="true" check_network="true" resolution="1280*720" use_com_ani="false" mini_ver="">
`  `<exec_engine>`/mnt/browser/run3556`</exec_engine>
`  `<exec_app>`30`</exec_app>
</item>
<item id="picasa" type="swf" use_magic="true" check_network="true" resolution="960*540" use_com_ani="false" mini_ver="">
`  `<exec_engine>`/mnt/addon/stagecraft/bin/stagecraft`</exec_engine>
`  `<exec_app>`picasa/exec_picasa.swf`</exec_app>
</item>
`.`
`.`

As you see in this snippet the first application ('facebook') is browser
based as where the second one ('picasa') is implemented with Adobe
Flash.

# browser_application.txt

In this configuration file all browser implemented Netcast apps are
listed and configured in detail. It contains the application id that is
references in config.xml's <exec_app> tag and configures the URL and
some other options.

`#application_id(1)`<tab>`url(2)`<tab>`spatialnavigation(3)`<tab>`virtualkeyboard(4)`<tab>`loadingmessage(5)`<tab>`keycodes(6)`<tab>`accept-language(7)`<tab>`fullbrowserUI(8)`
`#The (1) is application id : is numeric`
`#The (2) is Application URL : is char string`
`#The (3)(4)(5)(7) have 1 or 0, 1 means true, 0 means false`
`#The (6) has 1(hbbtv) or 2(others)`
`#The (7) is option for accuweather application, but, there could be other application like that, so it can be a option`
`#The (8) is option for full browser UI, actually for the full browser this option have to be 1, but other application can be optional`
`#The (9) is option for saving cookie as a file in /tmp`
`#The (10) is what default language in HTTP header`
`#The (11) is background color : 1 means dark gray, 0 means black`
`#ORANGE = 2, BIGPOND = 3, FULLBROWSER = 4, ACCUWEATHER = 5, MAXDOME = 6`
`#SINA = 7, GLOBO = 8, UOL = 9, TERRA = 10, SDP = 11`
`#application_id(1)`<tab>`url(2)`<tab>`spatialnavigation(3)`<tab>`virtualkeyboard(4)`<tab>
`#loadingmessage(5)`<tab>`keycodes(6)`<tab>`accept-language(7)`<tab>`fullbrowserUI(8)`<tab>
`#cookiefilesave(9)`<tab>`defaultlanguage(10)`<tab>
`#backgroundcolor(11)(0,0)forMouseOff(12)`<tab>`magic_remocon(13)`<tab>`CPcantakeEXITkey(14)`<tab>
`#CPSpecificUAString(15)`
`.`
`.`
`30 `<http://facebook.lg.funspot.tv/index.php>` 0   0   0   1   1   0   1   en  1`
`.`
`.`

This snippet shows the configuration of the browser based 'facebook' app
that is referenced in the config.xml snippet above.