<!-- # Kai-Board v1
Custom 65% compact keyboard made by I, Henry Wauzivuff. -->
<header align="center">
<h1>Kai-Board v1</h1>
<img src="assets/Screenshot 2026-10-01 165726.png">
<h4>Custom wireless 65% compact keyboard made by Henry Wauzivuff.</h4>
</header>

## Features
- Wireless potential + Rechargable battery slot
- 65% compact
- Joystick (my replacement of the Thinkpad trackball)
- 1x EC11 Rotary Encoder

In a future design, I hope to include a usb hub, on/off switches, LEDs & whatever makes better use of the IO expander I ended up using

## Images

### Schematic
(outdated)

![and now, this works!!](<assets/Fixed Schematic 2026-09-28 203737.png>)

### PCB
![art thing first](assets/kaiboardart.png)

### CAD
Onshape link that may or may not [work](https://cad.onshape.com/documents/7e4f9e7530ad3774807d336c/w/6a2b4c794cd4ebe03f2424c9/e/2e40ded4774df0623cc9d47f?renderMode=0&uiState=6abe04a7d032dd1321beeb5d)
![cad1](<assets/Screenshot 2026-10-01 165726.png>)

## BOM
| Qty | Item | Description | Cost (AUD/USD) | Link |
| --- | --- | --- | --- | --- |
| 67x | MX Switches | Key switches. Shouldnt be more than $1/pc | ~$0.5/piece, this is $18.99 AUD/45pc | https://www.camkeys.com.au/products/gateron-milky-yellow-pro?variant=50138752254249
| 67x | 1N4148 | Diodes | $2.35 for 80 moq 20 | https://www.lcsc.com/product-detail/C258182.html |
| 1x | Keycap Set | The specific look of the keyboard caps I'll end up going for | ~$47 oof | [EPOMAKER Aqua](https://epomaker.au/products/epomaker-aquashift-keycaps-set), Keynchron: ([campjoy why they selling keys](https://campjoy.us/product/cherry-profile-dye-sub-pbt-full-set-keycap-set-cyber-developer/)) |
| 1x | PCB | Well the PCB duh. Hardware projects always have me stuck here cuz of how hard it'd be to make any changes | $$ | https://cart.jlcpcb.com/quote |
| 1x | Case | housing duh | $ | [Print Legion](https://printlegion.hackclub.com) |
| 2x | PSP1000|Joystick maybe. 1 extra spare| $ | https://handheldlegend.com/products/analog-joystick-for-psp-1000 |
| 1x | 6u & 2u Stabiliser set | Backspace (2u), LShft Rntr (2.25u), RShft (2u) MX Stabilisers | $ | [https://mechanicalkeyboards.com/products/durock-stabilizers-plate-mount-clip-in-tkl-kit](https://mechanicalkeyboards.com/products/durock-stabilizers-plate-mount-clip-in-tkl-kit?variant=49817577324844&country=US&currency=USD&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&com_cvv=8fb3d522dc163aeadb66e08cd7450cbbdddc64c6cf2e8891f6d48747c6d56d2c) |
| 1x | 301230 | Lipo Battery 500mAh. Placed under the nrf on top of header pins to be a compact unit. These exact dimensions | $2 (possible scam) | [https://aliexpress.com/item/](https://www.aliexpress.com/item/32732458079.html?spm=a2g0o.productlist.main.5.518b1f629krtwf&algo_pvid=4e4df2b8-b7de-4edf-a95e-5e57bb996f07&algo_exp_id=4e4df2b8-b7de-4edf-a95e-5e57bb996f07-4&pdp_ext_f=%7B%22order%22%3A%22182%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21AUD%212.00%212.00%21%21%219.26%219.26%21%400b88ad2b17906635724894304e1329%2161434244877%21sea%21AU%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3Aaa1881c%3Bm03_new_user%3A-29895&curPageLogUid=VuQ5vmTiasBg&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A32732458079%7C_p_origin_prod%3A)|
|1x|MCP23017-E/SP GPIO Expanders|The expander IC for extras because of how many pins this needs. THT one|$ 3.09|https://www.lcsc.com/product-detail/C647352.html|
|1x|NRF52840 Supermini| Pro micro layout; the cheaper alternative for nice!nano | ~$5-9 | [www.aliexpress.com/item/](https://www.aliexpress.com/item/1005007383375306.html?spm=a2g0o.productlist.main.1.1e105567muweW9&algo_pvid=98b3e039-bd2b-4d13-afa3-f93626138c9b&algo_exp_id=98b3e039-bd2b-4d13-afa3-f93626138c9b-0&pdp_ext_f=%7B%22order%22%3A%224636%22%2C%22spu_best_type%22%3A%22price%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21AUD%215.79%215.59%21%21%213.70%213.57%21%40210327ef17969900003011131e0d19%2112000061059888829%21sea%21AU%218018149170%21X%211%210%21n_tag%3A-29919%3Bd%3Aaa1881c%3Bm03_new_user%3A-29895&curPageLogUid=WDiOJo7Gmprt&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005007383375306%7C_p_origin_prod%3A)|
| 2x | 12 pin FTM header pin | Supporting the Supermini with the lipo battery below it | $ | [https://www.lcsc.com/product-detail/C2905419.html](https://www.lcsc.com/product-detail/C2905419.html) |
<!-- 2u stabilisers fit too | ~~2x~~ | 2.25u MX Stabilisers|The ones for the left shift & right enter| $ | htt |-->
<!-- | 1x | 6.25u MX Stabiliser|Spacebar| $ | htt | -->

## References
Useful Links
- https://github.com/joric/nrfmicro/wiki
- https://github.com/RafaelCasamaximo/voidPointer
- https://github.com/ebastler/marbastlib (plugin & content manager)
- https://github.com/joric/nrfmicro/wiki/Pinout - Pinout, might be useful idk
- https://github.com/joric/nrfmicro/wiki/Alternatives/
