Some LG tv's can obtain their firmware updates via internet. Here is a
firmware check request that was dumped from an LD750.

<REQUEST> <PRODUCT_NM>BROADBAND DTV</PRODUCT_NM>
<MODEL_NM>HE_DTV_GP2B_AFAAABAA</MODEL_NM> <SW_TYPE>FIRMWARE</SW_TYPE>
<MAJOR_VER>03</MAJOR_VER> <MINOR_VER>03.15</MINOR_VER>
<COUNTRY>FR</COUNTRY> <DEVICE_ID>00:00:00:00:00:22</DEVICE_ID>
<AUTH_FLAG>N</AUTH_FLAG> <IGNORE_DISABLE>N</IGNORE_DISABLE>
<ECO_INFO>01</ECO_INFO> <CONFIG_KEY></CONFIG_KEY> </REQUEST>

Store the former xml content in a file 'request.ld750'. The
'download.sh' shell script does the request. Here it is:

` #/bin/sh`
` base64 request.$1 > request.$1.b64`
` wget `<http://snu.lge.com:5100/CheckSWManualUpdate.laf>` --post-file=request.$1.b64 -O answer.$1.b64`
` base64 -d answer.$1.b64 > answer.$1`

As you may notice both request and response was BASE64 encoded.

The download script and the request file have to be in the same
directory. Then you have to call 'download.sh ld750' and after that you
will find a file named 'answer.ld750' that contains the response.