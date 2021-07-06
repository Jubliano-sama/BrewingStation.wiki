Om dit project te realiseren maken we gebruik van vele al bestaande programma's en libraries. Zo gebruiken we voor het coderen de text-editors: VsCode (Nick) en PyCharm (Tommie). De code delen wij met elkaar en de Raspberry Pi middels Github. Om dingen direct op de Raspberry Pi aan te passen gebruiken wij xrdp en ssh zodat we de raspberry pi niet in zijn geheel aan hoeven te sluiten. Voor het hardware-design wordt Solidworks gebruikt omdat de apparaten in het VMBO daar goed mee overweg kunnen en het ons sterk aan werd geraden. Op moment maken wij gebruik van de externe GPIOzero en RPi.GPIO libraries voor het aansturen van de hardware via de Raspberry Pi. De Telegram-bot wordt aangestuurd door PyTelegramAPI, of kortgezegd telebot library.
<br><br>
De code is verdeeld in 4 files: <br>
bookController.py: het inboeken en ophalen van data in het lange termijngeheugen. <br>
main.py: De code die daadwerkelijk een drankje maakt met de informatie uit andere modules. en word aangeroepen door de telegrambot. <br>
hardwarecontroller.py: De code die de motoren aanstuurt. <br>
telegrambot: De file waarmee de machine start. en welke de communicatie via telegram doet.  
