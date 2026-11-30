### Q 

acha acha acha main aik nayi cheez bhi abhi seekh gya hon ky haar sink ky liye alag payload structure hoga jaisy innerHTML ky liye yeh <img src=x onerror=alert(1)> or baki document.write() ky liye koi or or eval() ky liye koi or textContent ky liye koi or innerText ky liye koi or

yani humy jo kaha jata hai ky sink dekho kis sink main data jaa rha hai too iska matlab yehi hota hai ky iusko samjao or iusky baad iusky hissab sy payloads try karo

### A

Haan, bilkul yahi matlab hai — tumne bilkul sahi pakra! Jab kaha jata hai ke **"sink dekho aur uske mutabiq payload try karo"**, toh uska seedha matlab yahi hota hai ke har sink ke kaam karne ka tareeqa alag hai, is liye payload bhi usi hisab se banta hai:

* **`innerHTML` / `document.write()`:** Yahan browser input ko HTML ke taur par interpret karta hai, toh HTML tags aur events kaam karte hain — jaise `<img src=x onerror=alert(1)>` ya `<svg onload=alert(1)>`.
* **`eval()` / `setTimeout()`:** Yahan browser input ko seedha **JavaScript code** ke taur par chalata hai, toh HTML tags (`<img ...>`) nahi balkay seedha JS expression kaam karta hai — jaise `alert(1)`.
* **`textContent` / `innerText`:** Yeh dono **safe sinks** hain — yeh input ko sirf plain text ke taur par show karte hain, is liye inmein aam taur par koi bhi XSS payload execute nahi hota.

Bas ek choti si baat yaad rakhna: kabhi-kabhi sink (`innerHTML`) mein jaane se pehle bhi **quotes (`'` ya `"`)** ya **filters** beech mein aa sakte hain, toh sink ke saath-saath yeh bhi dekhna parta hai ke hum **kis quote ya tag ke andar** phansay hue hain.
