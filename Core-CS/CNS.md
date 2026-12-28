# Encoding

- translates data from one format or structure into another so that systems can process, store, or transmit it reliably; makes data understandable for specific use cases like programs, OS or hardware devices; Converts diverse data types text, numbers, symbols into a uniform structure such as UTF-8 or ASCII thereby providg standardizn; 

- base64 - specific type of binary-to-text encoding; converts raw binary data (like images, audio files, or encrypted blocks) into a safe, printable set of ASCII characters; allows data to flow thru legacy(text-only) channels; prevents special character conflicts; however xpands data size by around 33%; not encryption

# Encryption

- plain txt + key -> encryptn -> cipher txt; intentionally reversible

- symmetric - same secret key used for encr and decr; preferred when 2 parties already share a secret; scalable per conncn(1 established session key can protect many records of commn); 

- key distribn problem - how the users get secret key in first place is a complication coz attacker can read that key and enjoy entire commn; done by mechanisms like asymmetric key encapsulatn; scalablt issues persist - If every pair of users in a system needs its own shared key, n users may req n(n-1)/2

- asymmetric key encapsuln - recipient cr8s pvt key, pub key is calculated from pvt key using a one way formula; pub key is used by sender to encrypt the msg which is then decrypted using pvt key; bcoz asymmetric cryptography (like RSA or ECC) relies on heavy mathematical operations involving large numbers and modular arithmetic, it is computationally slow and resource-intensive. Symmetric cryptography (like AES) uses simpler block-cipher operations that are blindingly fast and require fewer CPU cycles. this gives us the best of both worlds: the secure, un-sniffable setup of asymmetric key exchange combined with the high-speed performance of symmetric encryption; 

# Hashing

- takes arbitrary input and produces a fixed-size output; is designed to make recovering the original input computationally infeasible; to recover, compute the hash again and compare(enter the i.p test and compare if it both hashed output match)

- why are passwords hashed and not encrypted? if encrypted then sys needs a decrypn key, if hacker somehow gets its access it can decrypt all users; thus in hashing, authentication only requires proving that the supplied password produces the expected verifier; it does not require recovering the original password; 

even though hashing is fast and lightweight, passwords are usually low entropy and can be cracked by brute force from a attacker thus passwords must be deliberately computationally expensive; 

to fix such low entropy issues, salting is used which involves creating a random salt: before hashing data (like a password), the computer adds a long string of random, unique characters. every user gets a different random salt, the resulting hash changes completely making each password-hashing operation unique and pre-computed lookup tables completely useless. however salt is not secret and is stored alongside hash

- hash collision happens when a hash function generates the same index or hash value for two different input keys; bcoz a hash table has a limited number of slots, collisions are mathematically unavoidable when the number of possible inputs is larger than the number of available slots; 

- bcrypt and argon2 are cryptographic algorithms that are intentionally designed to store passwords so that they take noticeable fraction of second(100-200ms; though seems nothng, it ruins attacker's bf) to login; are made heavy from both time and space(for argon, this aspect is configurable) perspectives

# Digital certificates

- establishes authenticity of the server we try to reach(hacker may disguise itself as the server itself and share pub key, etc)

- digitally signed document that binds an identity to a pub key; usually contains - subject identity(eg. api.example.com), certi validity period, CA's digital sign, etc; however certi not automatically trustworthy & client must validate it; certi doesnt prove if site safe or not. phishing site can have valid certi for its domain thus it protects our conncn to the reqd domain but doesnt guarantee if the domain itself is safe

# Certificate Authority

- attackers could cr8 own certi thus such authorities establish trust; certi obtained by CA after validations performed by it; trusted CAs are maintained by OS, browsers or apps

- eg. include lets Encrypt, Digicert

# Digital Signature 

- cryptographic mechanism that allows a recipient to verify that data was signed using the private key corresponding to a particular public key; provides integrity and authenticity of the signing key; signed msg may be completely readable by anyone

- its creation involves hashing the msg to create a fixed size segment then applying pvt key to that hash

signer uses a signing algorithm and private key to produce a signature over specific data; recipient obtains the signed data and signature; recipient verifies the signature using the corresponding public key; thus pvt key is used to sign and pub key is used to verify

- why cant attacker create a digital sign? bcoz they do not possess the owner's private key, and extracting or guessing it from publicly available information is computationally impossible


# TLS

TLS protects http msgs; modern tls uses:
- ephemeral diffie-hellman key exchange <- mathematical method that lets two people create a shared secret key over a public network without ever sending the key itself; ephemeral means that both parties generate a brand-new, temporary key pair for every single session or connection. Once the session ends, those private keys are deleted immediately from memory; works like this - Two users, Alice and Bob, agree on two public numbers: a large prime number (p) and a base generator (g). Anyone can see these numbers. Alice picks a secret private number (a), and Bob picks his own secret private number (b). Alice calculates \(A = g^a \pmod p\) and sends A to Bob. Bob calculates \(B = g^b \pmod p\) and sends B to Alice. Alice takes Bob's value and raises it to her secret power (\(S = B^a \pmod p\)). Bob does the same with Alice's value (\(S = A^b \pmod p\)). Both arrive at the exact same secret key (\(g^{ab} \pmod p\))

# TLS handshake

1) client hello - lists tls versions supported, cipher suites, random string of data
2) server hello - picks tls version and cipher suite, sends its digital certi and its own random string
3) browser authenticates certi then both sides create their session key(symmetric)
4) both sides send finished msg encrypted with session key thus secure channel opens

however tls 1.3 trims the process by making the client guess server's preferred key exchange algo in server hello stage thus reducing from 2 round trip to 1; a 0 round trip version also exist from tls 1.3(just be aware)

# OWASP Top 10

is an industry-standard awareness document and reference list of the 10 most critical security risks to web applications published by owasp(Open Worldwide Application Security Project(an npo))

1) XSS - occurs when an app includes attacker-controlled content in a page in a way that the browser interprets as executable code; Suppose a social platform lets users post comments. A comment should be treated as data, but an unsafe rendering path may cause the browser to interpret part of it as HTML or JavaScript; malicious code running in client's env may perform actions as the user(tho doesnt automatically grant access to cookies, entire device); xss can be performed on dom,db,etc; 

defences include: context aware output escaping thereby neutralizg characters that have special meaning in the o/p context; sanitizing intentionally allowed rich html; using safe dom api; content security policy of browsers which restrict which scripts to load and execute; httponly cookies reduces risk of cookie theft as cant be accessed thru client side scripts

2) CSRF - attacker uses victim's session to access different endpoints disguising her as a genuine victim; it works like: user logs into trusted site and site stores valid cookie in user's browser; while still logged in, user might open a malicious site/link; such sites have malicious scripts which may make the victim's browser perform certain actions(eg. Send a request to ://bank.com); such req may include existing session cookies thus servers cant differentiate and processes the actions

defences include: csrf tokens - are secretly embedded to the trusted sites. for req sent to sv, token is also verified. mind that csrf req are executed on malicious site, this site cant read csrf tokens from trusted site due to same-origin policy thus req arrive w/o valid token and are rejected; samesite cookies - is a cookie attribute that gives web developers the power to control whether cookies are automatically sent along with requests originating from third-party websites. 3 settings - 'strict' - cookie is never sent in cross-site requests, 'lax' - withheld on cross-site subrequests (like images or scripts), but is sent when a user clicks a standard top-level link (<a href="...">), none - all req allowed; verify origin or referer for sensitive state changing reqs thereby checking where actually did the req come from

3) SQL Injection - malicious sql code inserted into i/p fields tricking the app into running unintended db commands; attacker can steal data, modify or delete data, etc

defences: use parameterized queries thus treating user i/p strictly as data(thus ORMs prevent sqli tho bad code may still make it vulnerable); app's db be accorded least privilege in terms of permissions thus reducg potential dmg; validate i/p accordg to expect types(length, range, formats) helps enforce business rules and reject invalid data

# CORS -

 browser-enforced mechanism that operates thru http headers which allows a sv to permit a webpage from one origin to access resources from a diff origin; exists bcoz browsers(follow a same-origin policy) by default block such req to protect user data; common use cases include api access, loading external web fonts, textures; condtns like cookie policies still apply; an origin consists of protocol(http), host(domain/ip), port(3000,etc) and two urls have same origin if all 3 match. http://example.com/a & http://example.com/b have same origin bcoz diff paths dont make origin diff; cors allows servers to explicitly list out permitted origins to read its responses thus barring malicious js from diff website to access sensitive server responses; browsers enforce cors whereas servers provide cors response headers that tell browsers which cross-origin requests are permitted;

    Header                                      Purpose 
Access-Control-Allow-Origin             Specifies which origin may read the response 
Access-Control-Allow-Methods            Specifies permitted methods for preflighted requests 
Access-Control-Allow-Headers            Specifies which request headers are allowed 
Access-Control-Allow-Credentials        Allows credentialed cross-origin access 
Access-Control-Expose-Headers           Allows JavaScript to read additional response headers 
Origin                                  Request header identifying the requesting origin 
Access-Control-Request-Method           Preflight header describing the intended method 
Access-Control-Request-Headers          Preflight header listing intended non-safelisted headers

browser sends preflight(is an OPTIONS req) req when cross-origin req doesnt qualify as cors safelisted req; usually req with put, json content(applicatn/json is not a cors safelisted content type) and authorizn header are sent as a preflight which is verified by sv and then real req is shared accordingly; however not every req triggers a preflight. normal get can be sent w/o one;
'my api works in postman but fails in browser':
- The most common culprit is Cross-Origin Resource Sharing (CORS). I open Browser DevTools, look at the Console and Network tabs, and check if the browser blocked the request because the backend server lacks the proper Access-Control-Allow-Origin headers;
- Verify Missing Headers or Payloads: Postman automatically generates headers like Content-Type: application/json. I inspect the Network tab to ensure the frontend code is explicitly sending the correct content type headers and authentication tokens (like Authorization: Bearer <token>); 
- Inspect Cookie and Session Security: If the API relies on sessions, Postman handles cookies easily, but browsers restrict cross-domain cookies unless the backend sets SameSite=None; Secure and the frontend request enables credentials: 'include'
- If I am still stuck, I 'Copy as cURL' directly from the browser's Network tab and import it into Postman to isolate whether the issue is the network layer or the code payload itself; "Copy as cURL" is a built-in browser developer tool feature that converts an active network request—including its URL, headers, cookies, and data payloads—into a command-line string. This allows you to replay, test, or debug the exact request inside your terminal or API clients like Postman