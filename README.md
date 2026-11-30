# Cinnagotchi
> Third-space Hack club Week 5!

Cinnagotchi, a cinnamon from Sanrio inspired tamagotchi and desktop pet, the environment eg. light intensity, temperature, humidity and inertial orientation would have an affect cinnamon.

## 💠 Project Overview 💠
This week's theme is cinnamon, and so we initially thought of making smtg related to the food but someone mentioned about the cartoon character cinnamon instead. After some discussion, we decided on making a tamagotchi and desktop pet. Ofc it can't just be any tamagotchi, it had to be more complicated and so we decided to stuff whatever sensor we could think of at that time.


P.S : What's better than just cinnamon roll? Cinnamon eating cinnamon roll!
<img width="32" alt="image" src="https://github.com/user-attachments/assets/f2445b33-8526-4466-9043-5e24fa1d558d" />


## Features

- Has ambient light sensor, temperature sensor that affects the pet.
- Cinnamon with animations.
- 3 button controls
- A cool minigame!
- Stare at cinnamon all day!

## Hardware
- 3 tactile button controls
- 2-inch lcd screen
- Temperature and humidity sensor
- Ambient light sensor
- Inertial measurement sensor
- Powered by ESP-32 S3 WROOM-1


## Cinnagotchi Schematic

<img width="1363" height="908" alt="image" src="https://github.com/user-attachments/assets/af9f25de-5869-4023-a566-f4bf9dd8bce0" />


## Cinnagotchi PCB

<table>
  <tr>
    <td> <img width="707" height="846" alt="image" src="https://github.com/user-attachments/assets/aefb3e09-0b95-4b27-b871-0250354c14bc" /> </td>
    <td> <img width="652" height="786" alt="image" src="https://github.com/user-attachments/assets/c908d00f-3fde-46d0-bf19-29fab8a9ad1f" /> </td>
  </tr>
  <tr>
    <td> <img width="972" height="947" alt="image" src="https://github.com/user-attachments/assets/dfbffc66-1d8d-4c97-a6b4-c08272199ebc" /> </td>
    <td> <img width="966" height="945" alt="image" src="https://github.com/user-attachments/assets/5df420cc-dfc3-46c0-95c7-e868a234e83e" /> </td>
  </tr>
</table>

🔴Red = 1st layer

🔵Blue = 4th layer

## Case

| Front | Back |
| --- | ---|
| <img width="409" height="324" alt="image" src="https://github.com/user-attachments/assets/1fc86be6-a6ea-4054-97dc-aa3a657e775d" /> | <img width="449" height="333" alt="image" src="https://github.com/user-attachments/assets/8d9d001f-20cc-4ff3-9ace-5de520da1405" /> |

- 3 tactile button in the middle
- USB-C port at the side

## Assembly

It's quite simple.
1. Connect the PCB and screen together.
2. Place them in their respective compartment in the bottom case and screw them to the standoffs.
3. Close the case by putting on the top case and screwing the them shut with m.2 screw on the cheeks.
4. Done. Have a cinnamon roll!

## BOM

| Part                | Value              | Qty. | Price  per  Lot  (USD) | Source                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ------------------- | ------------------ | ---- | ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Capacitor           | 10uF 0402          | 3    | 1.09                | https://www.aliexpress.com/item/1005007643143358.html?spm=a2g0o.productlist.main.1.2de71508zt10fQ&algo_pvid=8c261eb3-2d2c-4da2-ad45-004364b05f12&pdp_ext_f=%7B%22order%22%3A%22571%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005007643143358%7C_p_origin_prod%3A                                                                                                                 |
| Capacitor           | 22uF 0402          | 1    | 1.09                | https://www.aliexpress.com/item/1005007643143358.html?spm=a2g0o.productlist.main.1.2de71508zt10fQ&algo_pvid=8c261eb3-2d2c-4da2-ad45-004364b05f12&pdp_ext_f=%7B%22order%22%3A%22571%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005007643143358%7C_p_origin_prod%3A                                                                                                                 |
| Capacitor           | 100nF 0201         | 10   | 1.09                | https://www.aliexpress.com/item/1005007643143358.html?spm=a2g0o.productlist.main.1.2de71508zt10fQ&algo_pvid=8c261eb3-2d2c-4da2-ad45-004364b05f12&pdp_ext_f=%7B%22order%22%3A%22571%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005007643143358%7C_p_origin_prod%3A                                                                                                                 |
| Capacitor           | 4.7uF              | 1    | 0.75                | https://www.aliexpress.com/item/1005007643143358.html?spm=a2g0o.productlist.main.1.2de71508zt10fQ&algo_pvid=8c261eb3-2d2c-4da2-ad45-004364b05f12&pdp_ext_f=%7B%22order%22%3A%22571%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005007643143358%7C_p_origin_prod%3A                                                                                                                 |
| Capacitor           | 2.2nF              | 1    | 0.75                | https://www.aliexpress.com/item/1005007643143358.html?spm=a2g0o.productlist.main.1.2de71508zt10fQ&algo_pvid=8c261eb3-2d2c-4da2-ad45-004364b05f12&pdp_ext_f=%7B%22order%22%3A%22571%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005007643143358%7C_p_origin_prod%3A                                                                                                                 |
| Capacitor           | 10nF               | 1    | 0.75                | https://www.aliexpress.com/item/1005007643143358.html?spm=a2g0o.productlist.main.1.2de71508zt10fQ&algo_pvid=8c261eb3-2d2c-4da2-ad45-004364b05f12&pdp_ext_f=%7B%22order%22%3A%22571%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005007643143358%7C_p_origin_prod%3A                                                                                                                 |
| Polyfuse            | 1206               | 1    | 1.09                | https://www.aliexpress.com/item/1005005406783769.html?spm=a2g0o.productlist.main.3.277c4229Dwbbcn&algo_pvid=91108167-454e-4b68-baf7-5b0c6d899fdb&pdp_ext_f=%7B%22order%22%3A%22596%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005005406783769%7C_p_origin_prod%3A                                                                                                                 |
| USBC receptacle     | 16p                | 1    | 1.47                | https://www.aliexpress.com/item/1005010183133675.html?spm=a2g0o.productlist.main.5.25e31f896vnRf9&algo_pvid=52ba9f07-f1a8-46c2-8d96-a38f2a72c057&pdp_ext_f=%7B%22order%22%3A%22368%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005010183133675%7C_p_origin_prod%3A                                                                                                                 |
| Resistor            | 5.1K 0402          | 2    | 0.39                | https://www.aliexpress.com/item/1005006223106294.html?spm=a2g0o.productlist.main.16.576e6d65gEpTd2&aem_p4p_detail=202610180930023951994450511250006958380&algo_pvid=e22b9aa1-cb5f-4ee9-b2cb-43f3738ec327&pdp_ext_f=%7B%22order%22%3A%22584%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005006223106294%7C_p_origin_prod%3A&search_p4p_id=202610180930023951994450511250006958380_4 |
| Resistor            | 10k 0402           | 7    | 0.39                | https://www.aliexpress.com/item/1005006223106294.html?spm=a2g0o.productlist.main.16.576e6d65gEpTd2&aem_p4p_detail=202610180930023951994450511250006958380&algo_pvid=e22b9aa1-cb5f-4ee9-b2cb-43f3738ec327&pdp_ext_f=%7B%22order%22%3A%22584%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005006223106294%7C_p_origin_prod%3A&search_p4p_id=202610180930023951994450511250006958380_4 |
| Resistor            | 4.7k 0402          | 5    | 0.39                | https://www.aliexpress.com/item/1005006223106294.html?spm=a2g0o.productlist.main.16.576e6d65gEpTd2&aem_p4p_detail=202610180930023951994450511250006958380&algo_pvid=e22b9aa1-cb5f-4ee9-b2cb-43f3738ec327&pdp_ext_f=%7B%22order%22%3A%22584%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005006223106294%7C_p_origin_prod%3A&search_p4p_id=202610180930023951994450511250006958380_4 |
| NPN transistor      | S8050              | 2    | 4.17                | https://www.aliexpress.com/item/1005012741786182.html?spm=a2g0o.productlist.main.1.56c440409ut0Qa&algo_pvid=dad1b364-f727-4eee-b56a-f2c9d8c3ecbd&pdp_ext_f=%7B%22order%22%3A%2210%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005012741786182%7C_p_origin_prod%3A                                                                                                                  |
| Tactile push button | 6x3.5              | 3    | 1.31                | https://www.aliexpress.com/item/1005001861089000.html?spm=a2g0o.productlist.main.7.cd91449ej6fiBh&algo_pvid=939c6f2c-e72a-4e49-9647-c278209b4a45&pdp_ext_f=%7B%22order%22%3A%22635%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005001861089000%7C_p_origin_prod%3A                                                                                                                 |
| MCU                 | ESP32-S3 WROOM-1   | 1    | 4.36                | https://www.aliexpress.com/item/1005011743135480.html?spm=a2g0o.productlist.main.4.2f0e6ff0PF10wc&aem_p4p_detail=20261018093436134285777379820006963368&algo_pvid=c738fb1d-c5fb-4941-be6f-949bc4370a99&pdp_ext_f=%7B%22order%22%3A%221648%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005011743135480%7C_p_origin_prod%3A&search_p4p_id=20261018093436134285777379820006963368_1   |
| LDO                 | AMS1117-3.3        | 1    | 0.60                | https://www.aliexpress.com/item/1005009000664335.html?spm=a2g0o.productlist.main.1.733f4c71Sr1x0l&algo_pvid=2b806a55-92da-43b0-b5b4-d6e6600c7d98&pdp_ext_f=%7B%22order%22%3A%22302%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005009000664335%7C_p_origin_prod%3A                                                                                                                 |
| Bridge IC           | CP2102N-Axx-xQFN24 | 1    | 2.65                | https://www.aliexpress.com/item/1005009294148193.html?spm=a2g0o.productlist.main.1.7cec46f9M0E26v&algo_pvid=e05cf347-b7f2-4ab4-88b4-f39da3127992&pdp_ext_f=%7B%22order%22%3A%2238%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005009294148193%7C_p_origin_prod%3A                                                                                                                  |
| PCM                 | MAX98357A          | 1    | 5.47                | https://www.aliexpress.com/item/1005013191927375.html?spm=a2g0o.productlist.main.10.2bd23ce0nV3Fwg&algo_pvid=15685593-b51d-4dca-8320-c5fc76ce5389&pdp_ext_f=%7B%22order%22%3A%22-1%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005013191927375%7C_p_origin_prod%3A                                                                                                                 |
| IMU                 | MPU-6050           | 1    | 7.01                | https://www.aliexpress.com/item/1005009126921902.html?spm=a2g0o.productlist.main.2.1cef2cfftYSYAX&algo_pvid=b27541bc-524c-4bab-9334-cce721246a6b&pdp_ext_f=%7B%22order%22%3A%2214%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005009126921902%7C_p_origin_prod%3A                                                                                                                  |
| Light sensor IC     | BH1750FVI-TR       | 1    | 9.47                | https://www.aliexpress.com/item/1005012154250017.html?spm=a2g0o.productlist.main.2.762e587bPtZ002&algo_pvid=1e29a6da-165d-4d8c-a84e-eecfe0756158&pdp_ext_f=%7B%22order%22%3A%22-1%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005012154250017%7C_p_origin_prod%3A                                                                                                                  |
| Capacitive touch IC | TTP223-BA6         | 1    | 1.99                | https://www.aliexpress.com/item/32907763309.html?spm=a2g0o.productlist.main.3.6534733fd186ZI&algo_pvid=1b09e03b-ca03-42f3-86c7-b5fe9a9c195d&pdp_ext_f=%7B%22order%22%3A%2224%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A32907763309%7C_p_origin_prod%3A                                                                                                                            |
|PCB | PCB from jlcpcb | 5 | 8.00 + 5.81 (shipping) | https://cart.jlcpcb.com/shopcart/cart/ |
