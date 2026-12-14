## 🧪 Lab: Reflected DOM XSS

### 🔥 Summary:

This lab demonstrates a reflected DOM XSS vulnerability via a JSON response that is processed unsafely using JavaScript's `eval()` function. The goal is to inject a payload that breaks out of the JSON string and executes `alert(1)`.

---

### ✅ My Practical Walkthrough:

Main ne Burp Suite ka **Intercept** feature ON nahi kiya tha. Seedha lab website pe gaya aur search bar mein `"XSS"` likh kar search kiya.

Phir maine **Burp Suite > HTTP History** tab mein jaa kar woh request dekhi. Request ko **Send to Repeater** kiya. Wahaan response mein mujhe kuch aisa mila:

```json```
```{"searchTerm":"\"XSS\"", "results":[]}```

🔍 My Analysis:

Mujhe samajh aaya ke search term JSON string ke andar hai.

Agar mujhe XSS run karni hai to mujhe string ke andar se bahar nikalna hoga.

JavaScript mein agar koi string " "  mein ho, aur mujhe uske bahar nikalna hai, to mujhe escape character \ use karna hoga.

So, maine yeh payload banaya:


```\"-alert(1)}//```

🧠 Reasoning Behind the Payload:

```\"``` → Escape karke string ke bahar nikal gaya.

-alert(1) → JavaScript ka function call inject kiya.

} → JavaScript ka block close kiya (just like closing a JSON object or function block).

// → Jo baaki code hota, usko comment out kar diya taake koi error na aaye.


🧪 Final Step:

Maine yeh payload search bar mein daala:

```\"-alert(1)}//```

Jaise hi search kiya, alert(1) trigger ho gaya aur lab solve ho gaya ✅


---

🧾 Key Learnings:

JSON responses agar eval() ke through parse ho rahe hoon, to XSS possible hoti hai.

Backslash \ ka misuse karke JavaScript strings se bahar nikla ja sakta hai.

JavaScript blocks ({}) ko close karna zaroori hota hai, warna syntax error aata hai.

// se baaki ka JSON response comment out kiya jaa sakta hai.

DOM-based reflected XSS mein runtime behavior samajhna sabse important hota hai.


---

🛠️ Final Payload:

```\"-alert(1)}//```

---

### 1. eval() function kya hai aur is se kya hota hai?
Jaise print() ya console.log() ka kaam kisi cheez ko screen ya console par **dikhana** hota hai, waise hi JavaScript ke eval() function ka kaam kisi **text (string) ko JavaScript ka asli code samajh kar run (execute) karna** hota hai.
Socho tumhare paas ek simple text hai:
```javascript
let code = "2 + 3";

```
Agar tum console.log(code) karoge, to woh sirf "2 + 3" text dikhayega.
Lekin agar tum eval(code) karoge, to JavaScript us text ko apna code maan kar **calculate** karega aur jawab 5 dega.
#### Lab mein eval() ne kya kiya?
Server se ek JSON response aaya:
{"searchTerm":"...", "results":[]}
Ab JSON asal mein ek **data format** (text/string) hota hai, code nahi. Lekin agar website ka JavaScript us text ko JSON.parse() ke bajaye eval() ke andar daal deta hai, to JavaScript us poore text ko **code** samajh kar chalane ki koshish karta hai.
Jab tumne payload diya:
\"-alert(1)}//
To eval() ke andar woh code kuch is tarah ban gaya (conceptually):
var data = {"searchTerm":"" - alert(1)} // ...
Kyunki eval() har cheez ko JavaScript code ki tarah run karta hai, isliye usne alert(1) ko bhi ek valid JavaScript expression samajh kar **execute** kar diya aur pop-up aa gaya.
**Security mein eval() kyun khatarnak hai?**
Kyunki agar user ka input bina safai (sanitization) ke eval() tak pahunch jaye, to user arbitrary JavaScript chala sakta hai — aur yahin se XSS paida hoti hai. Isliye real-world apps mein eval() se bacha jata hai.
### 2. "Parse" karna kise kehte hain?
**Parse** karne ka matlab hota hai kisi raw data ya text ko **read kar ke uska structure samajhna** aur usay aisi form mein badalna jo program aasani se use kar sake.
Ek aasan misaal lo:
Tumhare paas ek kagaz par likha hai:
"Naam: Habib, Umar: 19"
Yeh abhi sirf ek plain text line hai. Agar tumhara program is mein se alag se **Naam** (Habib) aur **Umar** (19) nikal kar use karna chahta hai, to usay is text ko **parse** karna parega — yaani rules ke mutabiq tor kar (split/read kar ke) uska matlab nikalna parega.
#### JSON parsing ka kya matlab hai?
Jab server se JSON aata hai, to shuru mein woh sirf characters ki ek lambi string hoti hai:
'{"searchTerm":"XSS","results":[]}'
**JSON parse** karne ka matlab hai is string ko parh kar ek asli **JavaScript object** banana, taake code likh sake:
obj.searchTerm ya obj.results.
 * **JSON.parse()** sirf data ko safely object mein badalta hai; yeh code run nahi karta.
 * **eval()** string ko code ki tarah evaluate/run kar deta hai, jo JSON ke liye bohot galat aur unsafe tareeqa hai.
