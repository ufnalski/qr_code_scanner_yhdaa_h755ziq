# STM32 USB Host HID keyboard and mouse demo [STM32H755ZI-Q]
My goal was to communicate with a USB QR code scanner, e.g. [YHD-1100D](https://www.yhdaa.com/). They usually present itself to a host as a keyboard. I failed to do that using STM32 keyboard and mouse [example](https://www.youtube.com/watch?v=Co4ChSgVSek). What I learned during the process is that it is much easier to play with USB Device HID keyboard and mouse - just follow the structure of the generic report to be sent and a computer will recognize your STM32 as a keyboard or a mouse. However, there is no one standardized report sent by keyboards and mouses. This is why there are drivers that have to be installed to use a specific non-generic mouse. I'm not giving up - the scanner lands on my STM32 to-do list[^1][^2]. If you are interested in an STM32 USB Device HID keyboard, there is a related fun activity with [T-Rex Dinosaur Game](https://github.com/ufnalski/t_rex_game_player_g474re).

[^1]: [ESP32-S3 YHDAA QR code scanner](http://ufnalski.edu.pl/arduino_projects/usb_host_qr_code_scanner/)
[^2]: [ESP32 CAM QR code scanner](http://ufnalski.edu.pl/arduino_projects/qr_code_scanner_esp32_cam/)

![USB Host HID in action](/Assets/Images/usb_host_hid_in_action.jpg)
![USB Host HID logic analyzed](/Assets/Images/usb_keyboard_packet_letter_x_dsview.JPG)
![USB Host HID keyboard](/Assets/Images/usb_host_hid_keyboard.JPG)
![USB Host HID mouse 1](/Assets/Images/usb_host_hid_mouse_1.JPG)
![USB Host HID mouse 2](/Assets/Images/usb_host_hid_mouse_2.JPG)
![USB Host HID mouse 3](/Assets/Images/usb_host_hid_mouse_3.JPG)

# Missing files?
Don't worry :slightly_smiling_face: Just log in to MyST and hit Alt-K to generate /Drivers/CMCIS/ and /Drivers/STM32H7xx_HAL_Driver/ based on the .ioc file. After a couple of seconds your project will be ready for building.

> [!IMPORTANT]
> Some mouses (mice[^3]) use one byte per axis, other go for two bytes. A random mouse from my drawer (HiRO AERO [V.1]) uses twelve bits per axis, i.e. three bytes are used to code two signed integer values. Be prepared to rewrite the code to read a random mouse in the lab! It turns out that the updated HiRO AERO [V.2] uses [two bytes per axis](https://github.com/ufnalski/usb_host_hiro_aero_v2_mouse_h755ziq).

> [!NOTE]
> An exemplary lab activity can be moving the rectangle on the OLED display (press the blue button to see it) using a stock mouse.

[^3]: [Computer Mouses or Computer Mice?](https://medium.com/@adecressac/computer-mouses-or-computer-mice-df2dd5a89e06) (Medium)

# Hardware involved in the experiment
* [Mysz gamingowa HIRO Aero V2](https://allegro.pl/oferta/mysz-gamingowa-hiro-aero-v2-13994614394) (HIRO)
* [Klawiatura DELL KB740 US](https://dell24.pl/p/15890/Klawiatura-DELL-KB740-US) (DELL)
* [Kabel/adapter USB OTG micro](https://allegro.pl/listing?string=kabel%20usb%20otg%20micro) (e.g. Yesido, Ugreen, Phoneo)
* [DSLogic U3Pro16](https://www.dreamsourcelab.com/doc/DSLogic_U3Pro16_Datasheet.pdf) (DreamSourceLab)
* [YHD-1100D](https://www.yhdaa.com/handheld-scanner-yhd-1100-series/) (YHDAA)

# Readings
* [STM32 USB training - 11.4 USB HID host labs](https://www.youtube.com/watch?v=MlhUG4GsOT0) (STMicroelectronics)
* [USB HID mouse data packet](https://www.embeddedrelated.com/showthread/comp.arch.embedded/273071-1.php) (EmbeddedRelated)
* [USB Human Interface Devices](https://wiki.osdev.org/USB_Human_Interface_Devices) (OSDev Wiki)
* [USB human interface device class](https://en.wikipedia.org/wiki/USB_human_interface_device_class) (Wikipedia)
* [HID Usage Tables for Universal Serial Bus (USB)](https://usb.org/sites/default/files/hut1_2.pdf) (USB Implementers Forum, USB-IF)

# Call to action
Create your own [home laboratory/workshop/garage](http://ufnalski.edu.pl/control_engineering_for_hobbyists/2025_dzien_popularyzacji_matematyki/Dzien_Popularyzacji_Matematyki_2025.pdf)! Get inspired by [ControllersTech](https://www.youtube.com/@ControllersTech), [DroneBot Workshop](https://www.youtube.com/@Dronebotworkshop), [Andreas Spiess](https://www.youtube.com/@AndreasSpiess), [GreatScott!](https://www.youtube.com/@greatscottlab), [bitluni's lab](https://www.youtube.com/@bitluni), [ElectroBOOM](https://www.youtube.com/@ElectroBOOM), [Phil's Lab](https://www.youtube.com/@PhilsLab), [atomic14](https://www.youtube.com/@atomic14), [That Project](https://www.youtube.com/@ThatProject), [Paul McWhorter](https://www.youtube.com/@paulmcwhorter), [Max Imagination](https://www.youtube.com/@MaxImagination), [Nikodem Bartnik](https://www.youtube.com/@nikodembartnik), [Stuff Made Here](https://www.youtube.com/@StuffMadeHere), [Mario's Ideas](https://www.youtube.com/@marios_ideas), [Aaed Musa](https://www.aaedmusa.com/), and many other professional hobbyists sharing their awesome projects and tutorials! Shout-out/kudos to all of them! Promote [README-driven learning](http://ufnalski.edu.pl/proceedings/sene2025/Ufnalski_PE_formatted_SENE_2025.pdf) :slightly_smiling_face:

> [!WARNING]
> USB Host HID mouse and keyboard - do try them at home :exclamation:

210+ challenges to start from: [Control Engineering for Hobbyists at the Warsaw University of Technology](http://ufnalski.edu.pl/control_engineering_for_hobbyists/Control_Engineering_for_Hobbyists_list_of_challenges.pdf).

Initial commit date: :two::seven:.:one::two:.:two::zero::two::five:. To my gorgeous :two::two:-year-old wife, thank you for always being there for me :grey_exclamation:

Let's learn something from [cats](https://www.youtube.com/watch?v=FPaKi9Gs2Vo) :sunglasses:
