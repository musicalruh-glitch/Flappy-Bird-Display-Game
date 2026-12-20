### **Flappy Bird Display Game**

I built a hand held game, the in game name being  "Flappy Bird Soul." The game is inspired by Undertale, (like all my other Half Life projects) and it was originally supposed to be a Flappy Bird game, hence the name but it's inspired by the attack patterns in game Undertale, sharing the same sprites and music. All credits for sprites, attack patterns, style, and music go to Toby Fox, this product is not for commercial use, it's for my own leisure, because if they won't make the merch just make it yourself! In any case, go play Undertale, it's awesome :D

!!DISCLAIMER FOR THE READ ME!! If you are an Undertale fan, you will have a field day. If you are not, you will be bombarded by references.

---

<img width="931" height="707" alt="Screenshot 2026-10-29 234817" src="https://github.com/user-attachments/assets/14b04497-f3d1-4114-94bd-ae5dda4778b8" />

---

### **How it works:**

As I've mentioned, the game itself is heavily inspired by Undertale, every bit of it. I've had to make modifications since they're not the same thing -- obviously, but think of it as Undertale if it was a handheld Flappy-ish Bird game.

When you press the on/off button on the side, you're greeted with the title "Flappy Bird Soul" on the menu, along with a saved High Score and the prompt PRESS ANY TO START. To get started here, press any of the 4 directional buttons on the device to trigger the startup chime and launch straight into battle.

On the active gameplay screen you'll see the Undertale rectangular Battle Box, the HP: 20/20 counter in the top left, and your live SCR (score) counter in the top right. The entity you control? It's the classic soul from Undertale! It moves smoothly in 4 directions w/ no gravity (so not exactly flappy bird haha...). You'll have to dodge incoming obstacles like Papyrus's bone pillars or Toriel's fireballs, -- the two added attack patterns! Every obstacle you successfully dodge increases your score. If an obstacle hits your soul, it plays a damage sound effect and reduces your HP by 1. Once your HP is 0 you lose :(((

And the classic Game Over screen! You'll see big bold text reading "GAME OVER" accompanied by a descending chiptune shard-break sound effect, followed by a PRESS ANY TO RESET. Classic reset. When you reach this screen, as instructed press any button to save your high score and return to the main intro menu.

Usually for games like Flappy Bird there is no way to win the game (as far as I know); but that felt a bit half-baked for my taste, so if you last against the battle attacks for 10 whopping minutes,  you get the YOU WIN! display screen and the device tracks your total wins. Once you reach here, press any button to return to the menu for another run.

---

<img width="1919" height="1034" alt="Screenshot 2026-10-29 234835" src="https://github.com/user-attachments/assets/b1ece748-0c1d-4a4e-bba0-9dbd921d9029" />
<img width="1919" height="1027" alt="Screenshot 2026-10-28 222138" src="https://github.com/user-attachments/assets/08a68cd5-fba3-4496-aa36-85c40d85e751" />

---

### **!!IMPORTANT FOR BILL OF MATERIALS!!
In Halflife I was told to add all the materials I would be using including anything I already own at $0, but Halflife requires everything added to be a minimum of $0.01 so everything listed to be $0.01 are things I already have!! Look at the BOM below for instructions for the custom PCB, the rest is basically a repeat of what's written in the Halflife BOM. FOR THE CUSTOM PCB PLEASE CHANGE SHIPPING TO GLOBAL STANDARD DIRECT LINE AND CHANGE THE SURFACE FINISH FROM Hasl (with lead) TO LeadFree HASL.**

---

### **Flappy Bird Display Game Project Bill of Materials (BOM)**

| Part / Description | Qty | Unit Price | Total Price | Vendor | Link |
| --- | --- | --- | --- | --- | --- |
| **Custom PCB** (Fabricated circuit board) | 1 | $5.20 | $5.20 | JLCPCB | https://cart.jlcpcb.com/quote?stencilLayer=2&stencilWidth=100&stencilLength=100&stencilCounts=5&plateType=1&spm=Jlcpcb.Homepage.1010
| **Seed Studio XIAO ESP32-S3** (Microcontroller) | 1 | $1.51 | $1.51 | AliExpress | https://www.aliexpress.us/item/3256813209030802.html?src=google&src=google&albch=shopping&acnt=708-803-3821&isdl=y&slnk=&plac=&mtctp=&albbt=Google_7_shopping&aff_platform=google&aff_short_key=UneMJZVf&gclsrc=aw.ds&albagn=888888&ds_e_adid=&ds_e_matchtype=&ds_e_device=c&ds_e_network=x&ds_e_product_group_id=&ds_e_product_id=en3256813209030802&ds_e_product_merchant_id=5851713403&ds_e_product_country=US&ds_e_product_language=en&ds_e_product_channel=online&ds_e_product_store_id=&ds_url_v=2&albcp=19558607238&albag=&isSmbAutoCall=false&needSmbHouyi=false&gad_source=1&gad_campaignid=19566915268&gbraid=0AAAAAD6I-hEBTz-5jNlmDqvFRvfd-Af1r&gclid=CjwKCAjwgJHXBhBGEiwAHohJq0jmxRYXkAyNDjMiczX3DgCREABbyFcu1fEiNRO9FfYQuq9aGSnCexoC5ZEQAvD_BwE&gatewayAdapt=glo2usa
| **0.96 inch SPI OLED Display** (128x64 resolution) | 1 | $1.09 | $1.09 | AliExpress | https://www.aliexpress.us/item/3256810259894244.html?src=google&src=google&albch=shopping&acnt=708-803-3821&isdl=y&slnk=&plac=&mtctp=&albbt=Google_7_shopping&aff_platform=google&aff_short_key=UneMJZVf&gclsrc=aw.ds&albagn=888888&ds_e_adid=&ds_e_matchtype=&ds_e_device=c&ds_e_network=x&ds_e_product_group_id=&ds_e_product_id=en3256810259894244&ds_e_product_merchant_id=5851713403&ds_e_product_country=US&ds_e_product_language=en&ds_e_product_channel=online&ds_e_product_store_id=&ds_url_v=2&albcp=19558607238&albag=&isSmbAutoCall=false&needSmbHouyi=false&gad_source=1&gad_campaignid=19566915268&gbraid=0AAAAAD6I-hEBTz-5jNlmDqvFRvfd-Af1r&gclid=CjwKCAjwgJHXBhBGEiwAHohJqw27ODRaYlOE_lPz4eLpTx0uXy4irya2ANM2uJhlEW0BOKlUSSg7PhoCdeUQAvD_BwE&gatewayAdapt=glo2usa
| **Tactile Push Buttons** | 1 | $1.09 | $1.09 | AliExpress | https://www.aliexpress.us/item/3256808376799054.html?src=google&src=google&albch=shopping&acnt=708-803-3821&isdl=y&slnk=&plac=&mtctp=&albbt=Google_7_shopping&aff_platform=google&aff_short_key=UneMJZVf&gclsrc=aw.ds&albagn=888888&ds_e_adid=&ds_e_matchtype=&ds_e_device=c&ds_e_network=x&ds_e_product_group_id=&ds_e_product_id=en3256808376799054&ds_e_product_merchant_id=5851713403&ds_e_product_country=US&ds_e_product_language=en&ds_e_product_channel=online&ds_e_product_store_id=&ds_url_v=2&albcp=19558607238&albag=&isSmbAutoCall=false&needSmbHouyi=false&gad_source=4&gad_campaignid=19566915268&gbraid=0AAAAAD6I-hGDbaypQSEg9FIsHYtTg3l-U&gclid=CjwKCAjwgJHXBhBGEiwAHohJq2HiYEh7Nx0f8b8VAlV9QLfA9kqLMiwbQNcA2PXyUyvbKBT3iwDi2RoCYD0QAvD_BwE&gatewayAdapt=glo2usa
| **Piezo Buzzer** | 1 | $1.09 | $1.09 | AliExpress | https://www.aliexpress.us/item/3256806026983317.html?src=google&src=google&albch=shopping&acnt=708-803-3821&isdl=y&slnk=&plac=&mtctp=&albbt=Google_7_shopping&aff_platform=google&aff_short_key=UneMJZVf&gclsrc=aw.ds&albagn=888888&ds_e_adid=&ds_e_matchtype=&ds_e_device=c&ds_e_network=x&ds_e_product_group_id=&ds_e_product_id=en3256806026983317&ds_e_product_merchant_id=5851713403&ds_e_product_country=US&ds_e_product_language=en&ds_e_product_channel=online&ds_e_product_store_id=&ds_url_v=2&albcp=19558607238&albag=&isSmbAutoCall=false&needSmbHouyi=false&gad_source=1&gad_campaignid=19566915268&gbraid=0AAAAAD6I-hEBTz-5jNlmDqvFRvfd-Af1r&gclid=CjwKCAjwgJHXBhBGEiwAHohJq_DGYuMpHG2ntfV_2_tf42pQ_JDr3ubO-9eQ19pHfD63iBxA8MtnLxoCD8EQAvD_BwE&gatewayAdapt=glo2usa
| **Slide Switch** | 1 | $2.43 | $2.43 | AliExpress | https://www.aliexpress.us/item/3256808528195566.html?spm=a2g0o.order_list.order_list_main.29.10cd1802DjVFFu&gatewayAdapt=glo2usa

*Use gerber files to drag and drop in JLCPCB to order, and change shipping to Global Standard Direct Line
*Total Tax calculated is based off the fact that items that share the same source are put into a cart and then the shipping tax used for those items is combined to minimize cost
* **Total Tax & Shipping for the whole order:** $4.99

---
