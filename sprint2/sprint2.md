PREGUNTA 1

Un sector és la unitat física d'emmagatzematge més petita en què es divideix un disc dur, i la seva mida ve decidida de fàbrica pel fabricant del maquinari (normalment 512 o 4096 bytes), no per nosaltres en formatar.

PREGUNTA 2

El disc /dev/sdb té una mida de 512 bytes tant per al sector lògic (LOG-SEC) com per al físic (PHY-SEC). Es mostren dos valors per compatibilitat: el físic indica la mida real amb què el maquinari escriu les dades, mentre que el lògic és la mida que el disc simula cap al sistema operatiu perquè els programes o sistemes antics el puguin llegir sense problemes.   ￼

Captura 1

<img width="755" height="183" alt="image" src="https://github.com/user-attachments/assets/0b497518-ff70-45ea-aca6-c36f89d1acc0" />

PREGUNTA 3

Un bloc (o clúster en Windows) és l'agrupació d'un o més sectors contigus que forma la unitat mínima d'assignació d'espai d'un sistema de fitxers. A diferència del sector (que és físic i fix), el bloc és lògic i la seva mida la triem nosaltres en el moment de formatar la partició.

PREGUNTA 4

La partició ext4 (/dev/sdb1) té una mida de bloc de 2048 bytes (2 KiB) i hi caben 4 sectors de 512 bytes ($2048 / 512 = 4$). (Si es va formatar sense l'opció -b 2048, el bloc serà de 4096 bytes i hi cabran 8 sectors).

Captura 2

<img width="752" height="101" alt="image" src="https://github.com/user-attachments/assets/2ddc2cfd-89dc-416d-b4f9-2dac564f46ad" />

PREGUNTA 5

A la partició ext4 amb blocs de 2048 bytes, un fitxer de 3000 bytes ocupa 2 blocs (4096 bytes en total) i queden 1096 bytes buits. En una partició amb clústers de 64 KiB (65.536 bytes), ocupa 1 sol clúster, queden 62.536 bytes buits i cada clúster conté 128 sectors de 512 bytes ($65.536 / 512 = 128$).

Captura 3

<img width="758" height="258" alt="image" src="https://github.com/user-attachments/assets/931eb77a-b778-4e06-9333-6f7f2dc48e02" />

Captura 4

<img width="962" height="247" alt="image" src="https://github.com/user-attachments/assets/0b687578-eba8-472c-9c65-7e7553029289" />

Captura 5

<img width="717" height="120" alt="image" src="https://github.com/user-attachments/assets/f49e943c-8b97-4bd5-9cc0-38c0846dc426" />

Captura 6

<img width="530" height="145" alt="image" src="https://github.com/user-attachments/assets/75d60d6f-0ef2-4026-97d1-0f18833284c8" />
<img width="838" height="168" alt="image" src="https://github.com/user-attachments/assets/fd18deb6-3c7c-4551-8873-22200b3a96f5" />

Captura 7

<img width="896" height="364" alt="image" src="https://github.com/user-attachments/assets/b0fa3fe0-e264-479b-a024-6fb2c06f2334" />

PREGUNTA 6 

Sí, els resultats coincideixen exactament amb els càlculs (du -h mostra 4.0K a ext4 i 64K a NTFS). A radiologia prefereixen clústers de 64 KiB malgrat desaprofitar espai amb arxius petits perquè la immensa majoria dels seus fitxers són imatges DICOM molt pesades (de 10 MB a 250 MB), i fer servir clústers grans redueix la fragmentació i augmenta molt la velocitat de lectura i escriptura.
