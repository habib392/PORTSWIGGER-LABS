# ALL Keypoints:

1. $ aik prefix hai jo operators main iss liye use hota hai takay iun words jaisy ne, where ko normal word na samja jaye balky operator $ne, $where samjha jaye

2. MongoDB ky sub operators $ sy hi shuru hoty hain chahe backend (php, node.js (JS), python, java) main hoo

3. Data exfiltration ka matlab database ya system se chupke se sensitive data (password, token) bahar nikalna hai.

4. JSON aur XML coding/programming languages nahi balkay data formats (lifafay) hain; HTML UI render karta hai aur JS tab chalti hai jab sink (jaise `$where` ya `eval()`) mile.

5. Burp Suite mein request ka format `Content-Type` (`application/json`, `application/xml`, form-data) se pehchano.

6. Operator injection mein `$ne` auth/filter bypass ke liye aur `$regex` (`^a.*`) bina JS ke character-by-character extraction ke liye use hota hai.

7. `$where` ke andar di gayi string ko MongoDB JS engine evaluate karta hai; `Object.keys(this)[i]` se field names aur `this.field.match()` se values nikalti hain.

8. Relational DBMS woh hoty hain jinn main data tables or columns main rakha jata hai. Non relational DBMS woh hoty hain jahan data tables or columns main nhi hota.

9. NoSQL ek DBMS hai, RDBMS nhi yani yahan data SQL tables ki jagah document/key-value/graph model main hota hai. Yani
documents or collection main.

10. NOSQL main MongoDB JSON format use krta hai or isi main operators bhi use hoty hain lekin zaroori nahi ke har NoSQL JSON hi bole (jaise Redis commands) waghaira.

11. NOSQL main MongoDB sub sy zyada common or yahan bhi iusi ky according sub kuch btaya gya hai.

12. NOSQL main database ko query SQL language main nhi di jati balky har NoSQL database ka apna query/command tareeqa hota hai jaisy MongoDB ka MQL (MongoDB Query Language).

13. NOSQL main 2 types ki injection hoti hai syntax injection or operator injection. synatax injection SQLi jaisy hoti hai yani query ko break kr ky bahir nikala jata hai. Lekin syntax injection itni easily nhi milti iss liye zyada zor operator injection main diya jata hai.


