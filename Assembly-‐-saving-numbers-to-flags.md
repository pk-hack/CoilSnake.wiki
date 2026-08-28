You're writing a cool asm patch when you realize that you want to save a number to the current save file, so it sticks around even if the player resets. How do you do that?

There are a bunch of ways, but the easiest is just to overwrite some flags. This has the advantage of being compatible with any patches that rearrange SRAM, such as coop's extended flags patch.

The easiest way to explain this is through an example:
- flags 57 through 64 for the current save file are stored in RAM at 0x7E9C0F
- make sure your hack isn't using any of those flags
- write your assembly hack to LDA/STA your number from 0x7E9C0F (make sure you're using 8-bit mode!)
- that's it! The game's save/load code will handle the rest

If you want a number that goes higher than 255, or just can't be bothered to use 8-bit mode:
- pick two bytes in a row of flags, like 57 through 72, stored at 0x7E9C0F-0x7E9C10
- LDA/STA to 0x7E9C0F
- That's it!

Okay, well how do I know which flags correspond to which address?
Glad you asked, here's a giant table.
| First flag  | Last flag | Address |
| ----------- | --------- | ------- |
|1|8|9C08|
|9|16|9C09|
|17|24|9C0A|
|25|32|9C0B|
|33|40|9C0C|
|41|48|9C0D|
|49|56|9C0E|
|57|64|9C0F|
|65|72|9C10|
|73|80|9C11|
|81|88|9C12|
|89|96|9C13|
|97|104|9C14|
|105|112|9C15|
|113|120|9C16|
|121|128|9C17|
|129|136|9C18|
|137|144|9C19|
|145|152|9C1A|
|153|160|9C1B|
|161|168|9C1C|
|169|176|9C1D|
|177|184|9C1E|
|185|192|9C1F|
|193|200|9C20|
|201|208|9C21|
|209|216|9C22|
|217|224|9C23|
|225|232|9C24|
|233|240|9C25|
|241|248|9C26|
|249|256|9C27|
|257|264|9C28|
|265|272|9C29|
|273|280|9C2A|
|281|288|9C2B|
|289|296|9C2C|
|297|304|9C2D|
|305|312|9C2E|
|313|320|9C2F|
|321|328|9C30|
|329|336|9C31|
|337|344|9C32|
|345|352|9C33|
|353|360|9C34|
|361|368|9C35|
|369|376|9C36|
|377|384|9C37|
|385|392|9C38|
|393|400|9C39|
|401|408|9C3A|
|409|416|9C3B|
|417|424|9C3C|
|425|432|9C3D|
|433|440|9C3E|
|441|448|9C3F|
|449|456|9C40|
|457|464|9C41|
|465|472|9C42|
|473|480|9C43|
|481|488|9C44|
|489|496|9C45|
|497|504|9C46|
|505|512|9C47|
|513|520|9C48|
|521|528|9C49|
|529|536|9C4A|
|537|544|9C4B|
|545|552|9C4C|
|553|560|9C4D|
|561|568|9C4E|
|569|576|9C4F|
|577|584|9C50|
|585|592|9C51|
|593|600|9C52|
|601|608|9C53|
|609|616|9C54|
|617|624|9C55|
|625|632|9C56|
|633|640|9C57|
|641|648|9C58|
|649|656|9C59|
|657|664|9C5A|
|665|672|9C5B|
|673|680|9C5C|
|681|688|9C5D|
|689|696|9C5E|
|697|704|9C5F|
|705|712|9C60|
|713|720|9C61|
|721|728|9C62|
|729|736|9C63|
|737|744|9C64|
|745|752|9C65|
|753|760|9C66|
|761|768|9C67|
|769|776|9C68|
|777|784|9C69|
|785|792|9C6A|
|793|800|9C6B|
|801|808|9C6C|
|809|816|9C6D|
|817|824|9C6E|
|825|832|9C6F|
|833|840|9C70|
|841|848|9C71|
|849|856|9C72|
|857|864|9C73|
|865|872|9C74|
|873|880|9C75|
|881|888|9C76|
|889|896|9C77|
|897|904|9C78|
|905|912|9C79|
|913|920|9C7A|
|921|928|9C7B|
|929|936|9C7C|
|937|944|9C7D|
|945|952|9C7E|
|953|960|9C7F|
|961|968|9C80|
|969|976|9C81|
|977|984|9C82|
|985|992|9C83|
|993|1000|9C84|
|1001|1008|9C85|
|1009|1016|9C86|
|1017|1024|9C87|



