Welcome to the W600_Tcp_To_Serial_Bridge wiki!

# W600_Tcp_To_Serial_Bridge
### TCP-Server for serial bridging over WLAN for WEMOS W600

[Some infos to W600-Processor and AirW602-Board](https://github.com/SeeedDocument/W600_Module/tree/master/res)

[Module Air602](https://www.seeedstudio.com/Air602-WiFi-Module.html)

[Development-Board](https://www.seeedstudio.com/Air602-WiFi-Development-Board.html) and [Pin-Reference](https://github.com/w600/sdk/blob/master/include/driver/wm_io.h)

[Specs and documents](http://www.winnermicro.com/en/html/1/156/158/536.html) and [manufacturer overview/documents](http://www.winnermicro.com/en/html/1//156/158/index.html) SoC-MCUs: W600, W601, W500

[Micropyhon-Ports](https://github.com/micropython/micropython/pull/4679) and very useful [3rd party introduction](https://www.digi.com/resources/documentation/digidocs/PDFs/90002219.pdf)

[SECBOOT-Bootloader](https://docs.pycom.io/gettingstarted/programming/safeboot/) and [persistence](https://forum.seeedstudio.com/t/changing-at-firmware-to-micopython-img-file-is-not-persistent-after-reset/251576)

[logging](https://github.com/micropython/micropython-lib/blob/master/logging/logging.py)

[usocket](https://docs.pycom.io/firmwareapi/micropython/usocket/)

[Usage](https://forum.fhem.de/index.php?topic=110180.0) in Fhem-forum (german, Home-Automation)

This module uses: *W60X_MicroPython_1.10_B1.5_img\1M_Flash*

<img src="https://github.com/juergs/W600_Tcp_To_Serial_Bridge/blob/master/pictures/air602%20w600%20wifi%20development%20board%20usb%20interface%20ch340n.png" width="800"/>
<img src="https://github.com/juergs/W600_Tcp_To_Serial_Bridge/blob/master/pictures/air602%20w600%20wifi%20development%20board%20usb%20interface%20ch340n_nah.png" width="200"/>

# How-To:
The Module Air602 will be delivered with a AT-command firmware, which in my opinion is completly waste of time using it. ;-(

[Micropython image from Winner](http://www.winnermicro.com/en/upload/1/editor/1573450100756.zip)

[Micropython Image sources](http://www.winnermicro.com/en/upload/1/editor/1573450104930.zip)

[Manual "Micropython-User Guide"](http://www.winnermicro.com/en/upload/1/editor/1573450100546.pdf)

[Micropython_Lib](https://github.com/micropython/micropython-lib)

[Get started with Wemos W600](https://docs.wemos.cc/en/latest/tutorials/w600/get_started_with_micropython_w600.html) and [w600-micropython get startet](http://www.ultratechie.com/projects/w600-micropython/)

[Bootloader+AT-Firmware](https://download.w600.fun/?dir=firmware)

[Tutorial Blink](https://yoursunny.com/t/2018/Air602-blink/)

[Tutorial Weatherstation](https://yoursunny.com/t/2018/Air602-weather/)

[VSCode](https://lemariva.com/blog/2018/12/micropython-visual-studio-code-as-ide) Development with pymakr



There would be two modes on programming Micropython to the board:

So, first action would be to reprogram the board's firmware using this pyton-upload-script from [here](https://github.com/vshymanskyy/w600tool)

Usage: 

    python3 "D:\Air602\_software\w600tool-0.1\w600tool.py" -p COM15 --upload-baud 115200 --upload "D:\Air602\_firmware\W60x_MicroPython_1.10_B1.5_img\W60X_MicroPython_1.10_B1.5_img\1M_Flash\wm_w600_gz.img"`code`

This will erase the AT-Firmware install the Micropython not persistent on the board.
Bootloader is not touched.. After Reset there will be only SECBOOT-Boatloader present and printints via connected 
serial adapter "

This Sample shows upload from an Arduino build inside Arduino-IDE via "Upload"-process:
See [boadmanager-workaround](https://forum.seeedstudio.com/t/arduino-integration-via-boardmanager-fails-installing-board-type-w600/251387)
and [upload workaround](https://github.com/juergs/w600-arduino_upload-workaround) to circumvent buggy implementation.


    C:\Users\js\AppData\Local\Temp\arduino_build_131628>python3 “D:\Air602_software\w600tool-0.1\w600tool.py” -p COM15 --upload C:\Users\js\AppData\Local\Temp\arduino_build_131628/sketch_apr16a.ino.gz.img --upload-baud 115200
    Opening device: COM15
    Uploading C:\Users\js\AppData\Local\Temp\arduino_build_131628/sketch_apr16a.ino.gz.img
    0% [##############################] 100% | ETA: 00:00:00
    Total time elapsed: 00:00:27
    Reset board to run user code…

If Arduino is your preferred programming tool (C/C++):

if you want to download and install the board definition of W600.

    Add W600 board manager URL from File -> Preference
    Copy and paste the link https://raw.githubusercontent.com/salmanfarisvp/snippet/master/package_wmcom_index.json
    Open Board Manager Tools -> Board -> Board Manager
    search for W600 and click install.
    
Second method: make Micropython-Image with Bootloader (.fls) persistent, by switching the board, holding PA_0 low, on!
The developers had forgotten to add an extra pad exactly for that requirement. 
So you will have to target directly pin 13 on the cpu-chip!

<img src="https://github.com/juergs/W600_Tcp_To_Serial_Bridge/blob/master/pictures/W600_PA0_Bootmode.png" width="400"/>


Using **download.py** instead of **w600tool.py**! 

    *REM python3 "D:\Work_STM32\_Hardware\Air602\_software\w600tool-0.1\w600tool.py" -p COM15 --upload-baud 115200 --upload "D:\Work_Air602\_firmware\W60x_MicroPython_1.10_B1.5_img\W60X_MicroPython_1.10_B1.5_img\1M_Flash\wm_w600.fls"*
    REM remember to push PA0 constantly to GND during update-process
    REM using download.py instead of w600tool.py! 
    cd D:\Work_Air602_software\w600tool-0.1
    python .\download.py -p COM15 -b 115200 --upload D:\Work_Air602_firmware\W60x_MicroPython_1.10_B1.5_img\W60X_MicroPython_1.10_B1.5_img\1M_Flash\wm_w600.fls
    pause*

[Upload source code](https://www.digi.com/resources/documentation/digidocs/90002219/tasks/t_xb_socket_basic.htm)

This script [WLAN Connect with FTP-Server](https://github.com/juergs/W600_Tcp_To_Serial_Bridge/blob/master/connect_jsi_main.py) manages the Ethernet connection to the board. Enabling a ftp-server for code download.

I prefer [Teraterm](https://ttssh2.osdn.jp/index.html.en) with serial connections. 
Enter Python-code easyly via copy&paste onto the board:
*Copy source to clipboard enter CTRL-E in terminal and right-click  mouse-button to upload code in raw-REPL-mode. *

Upload [w600_net2ser.py](https://github.com/juergs/W600_Tcp_To_Serial_Bridge/blob/master/w600_net2ser.py) via FTP to board.

You can persist this script, starting after Reset by adding this to **main.py**:

    import w600_net2ser

    w600_net2ser.main()


<img src="https://github.com/juergs/W600_Tcp_To_Serial_Bridge/blob/master/pictures/MapleSDuino-Serial_Bridge_W600.png" width="800"/>



## Room for improvements:

Yes, resolve blocking **_socket.recv()_**-method ...

[non blocking](https://medium.com/vaidikkapoor/understanding-non-blocking-i-o-with-python-part-1-ec31a2e2db9b)

[convert-bytes-to-a-string](https://stackoverflow.com/questions/606191/convert-bytes-to-a-string)

[esp8266](https://github.com/micropython/micropython/issues/3164)

[Socket@Micropython](http://docs.micropython.org/en/v1.9.3/pyboard/library/usocket.html)

## Development 
via [RAW-REPL-MODE](https://pycopy.readthedocs.io/en/latest/reference/repl.html): 

by pressing CTRL-D in terminal and right mouse-button-click: 
  
![clipboard](https://github.com/juergs/W600_Tcp_To_Serial_Bridge/blob/master/pictures/MicroPython%20and%20TeraTerm%20in%20raw-repl-mode-pastnig%20code%20via%20clipboard.png)

Check implemented modules by entering in terminal-console:

    >>> help()

or list intrinsic modules

    >>> help("modules")

    >>> help("modules")
    __main__          machine           uctypes           uselect
    _boot             math              uerrno            usocket
    _onewire          micropython       uhashlib          ustruct
    _thread           network           uheapq            utime
    builtins          ntptime           uio               utimeq
    cmath             sys               ujson             uwebsocket
    easyw600          uarray            uos               uzlib
    framebuf          ubinascii         urandom           w600
    gc                ucollections      ure
    Plus any modules on the filesystem

and via code.completion (!):

    >>> import machine
    >>> machine.
    __class__       __name__        ADC             DEEPSLEEP_RESET
     GPIO_WAKUP      I2C             PSLEEP          PSWAKEUP
     PWM             PWRON_RESET     Pin             RTC
     SPI             Signal          TIMER_WAKUP     Timer
     UART            WDT             deepsleep       disable_irq
     enable_irq      freq            idle            reset
     reset_cause     sleep           time_pulse_us   unique_id
     wake_reason
    >>> machine.

    >>> import socket
    >>> socket.
    __class__       __init__        __name__        AF_INET
    AF_INET6        IPPROTO_IP      IPPROTO_TCP     IPPROTO_UDP
    IP_ADD_MEMBERSHIP               SOCK_DGRAM      SOCK_RAW
    SOCK_STREAM     SOL_SOCKET      SO_REUSEADDR    getaddrinfo
    socket
    >>> socket.

Specific method-implementation may vary heavily from MP-version to board-type! 
And even to their documentation ;-(

![socket_module prototypes](https://github.com/juergs/W600_Tcp_To_Serial_Bridge/blob/master/pictures/Air602__firmware_W60X_MicroPython_1.10_B1.5_src_ports_w60x_modules_modus.png)