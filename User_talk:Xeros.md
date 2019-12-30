### ugly summary

  -
    m: lets make common repository? as far we go, as much we need
    shared/common files

<!-- end list -->

  -
    x: new project based on current code and rewrite (or just use some
    shared scripts?)

<!-- end list -->

  -
    x: currently we have 3 different projects - LGMOD, LGMOD S7 and
    OpenLGTV BCM
    x: on all boot code is currently different but can be (almost) the
    same
    m: openrelease is the same, server mode is the same, patches are the
    same, scripts like remote.cgi

<!-- end list -->

  -
    x: platform checks will be there in boot scripts
    x: create_img will generate 3 images for all three projects
    x: common busybox config (partial): common applets/tools

<!-- end list -->

  -
    x: we need goals and plan with group boot code for 'mounts',
    'platform checks', 'webui', 'tools'...
    x: we need platform specific info - to take into account while
    writing scripts
      -
        x: like rootfs size, libs, binaries needed,...
        x: how RELEASE behaves and usb available without RELEASE or not

<!-- end list -->

  -
    l: xeros, good idea but imho platforms have alot of differences
    x: I know it would need much work at the beginning... but platform
    differences are not that much to not script them
    l: two thumbs up, so i need to thumb up for that project too :). you
    are right. sounds very reasonable

<!-- end list -->

  -
    m: we could start it two ways: nice, slow, hard, docs... Or mix all
    that we have together, make it work and then (someone to) fix it (if
    he can). It is more easy to rewrite one script than to fix it.
    m: Not every change in shared files will break the other platforms -
    it will be more help than damage
    m: how useful will be common repository if one decide to use custom
    kernel

### platforms

  -
    list: S6, S7, BCM
      -
        3 letters notation: SN6, SN7, BCM
        Or more, example: SN72L0 = (SN\[67\]|BCM)\[23\]\[PLE\]\[01\] =
        code 2d|3d plasma|lcd|led 2010|2011

<!-- end list -->

  -
    rootfs size
      -
        SN6: 1,5 MB
        SN7: 7,0 MB (many libs from LG)
        BCM: 3,0 MB

<!-- end list -->

  -
    lginit size
      -
        SN7: 384 KB

<!-- end list -->

  -
    CPU
      -
        SN7: 504 MHZ

<!-- end list -->

  -
    RAM (command free, column total)
      -
        SN7; 56MB - 72MB - depends of dvr, bluetooth, plasma/lcd

<!-- end list -->

  -
    JFFS - user; cmn_data; authcxt(free)
      -
        SN7: 1M; 640KB; 640KB (254KB but no files inside)

<!-- end list -->

  -
    Specifics
      -
        SN6: RELEASE.cfg is readwrite - model partition is jffs

### goals

  -
    services we should do it in way simmilar to other linux distros in
    /etc/init.d/ and symlinked scripts into /etc/rc2/3.d/...
    common logging