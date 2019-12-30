If you have a [lirc](http://www.lirc.org) or
([winlirc](http://winlirc.sourceforge.net)) infrared
[transmitter](http://www.lirc.org/transmitters.html) you can use these
codes to enter the service menu:



    begin remote

      name   LG_SERVICE_MENU
      flags RAW_CODES
      eps            55
      aeps          100

      ptrail        534
      repeat  9145  2222
      gap    40702


          begin raw_codes

              name SERVICE_MENU
                 9056    4673     545     591     536     598
                  531    1678     551     608     476     638
                  557     552     581     612     517     608
                  582    1693     543    1706     532     589
                  539    1709     480    1732     586    1638
                  642    1702     567    1667     495    1741
                  516    1686     551    1707     508    1755
                  505    1708     574    1638     573    1644
                  595    1670     568     655     595     547
                  585     513     644     530     587     525
                  535     626     573     568     625     507
                  612

              name IN_START
                 9000    4600     550     600     550     600
                  550    1700     550     600     550     600
                  550     600     550     600     550     600
                  550    1700     550    1700     550     600
                  550    1700     550    1700     550    1700
                  550    1700     550    1700     550    1700
                  550    1700     550     600     550    1700
                  550    1700     550    1700     550    1700
                  550    1700     550     600     550     600
                  550    1700     550     600     550     600
                  550     600     550     600     550     600
                  550


              name EZ_ADJUST
                 9000    4600     550     600     550     600
                  550    1700     550     600     550     600
                  550     600     550     600     550     600
                  550    1700     550    1700     550     600
                  550    1700     550    1700     550    1700
                  550    1700     550    1700     550    1700
                  550    1700     550    1700     550    1700
                  550    1700     550    1700     550    1700
                  550    1700     550     600     550     600
                  550     600     550     600     550     600
                  550     600     550     600     550     600
                  550



          end raw_codes

    end remote


This should also work:


    begin remote

          name LG
          bits 16
          flags SPACE_ENC|CONST_LENGTH
          eps 30
          aeps 100

          header 9061 4473
          one 591 1660
          zero 591 521
          ptrail 590
          pre_data_bits 16
          pre_data 0x20DF
          gap 108029
    #      toggle_bit_mask 0x0

          begin codes
                lg_ez_adj 0x00ff
                lg_in_start 0x04fb
                lg_in_stop 0x05fa
                lg_power 0x10EF
                lg_input 0xD02F
                lg_tv/radio 0x0FF0
                lg_q.menu 0xA25D
                lg_menu 0xC23D
                lg_guide 0xD52A
                lg_up 0x02FD
                lg_left 0xE01F
                lg_right 0x609F
                lg_down 0x827D
                lg_ok 0x22DD
                lg_return/exit 0x14EB
                lg_info 0x55AA
                lg_av_mode 0x0CF3
                lg_vol_up 0x40BF
                lg_vol_down 0xC03F
                lg_mark/fav 0x7887
                lg_mute 0x906F
                lg_page_up 0x00FF
                lg_page_down 0x807F
                lg_1 0x8877
                lg_2 0x48B7
                lg_3 0xC837
                lg_4 0x28D7
                lg_5 0xA857
                lg_6 0x6897
                lg_7 0xE817
                lg_8 0x18E7
                lg_9 0x9867
                lg_0 0x08F7
                lg_list 0xCA35
                lg_q.view 0x58A7
                lg_red 0x4EB1
                lg_green/stop 0x8E71
                lg_yellow/play 0xC639
                lg_blue/pause 0x8679
                lg_text 0x04FB
                lg_t.opt/rev 0x847B
                lg_subtitle/ffw 0x9C63
                lg_rec 0xBD42
                lg_simplink 0x7E81
          end codes
    end remote