# OWASP Top 10 (2017)

OWASP collects data from security organisations and infividuals to determine what the top 10 most prevalent attacks are, to educate developers so they can defend against them.

## 1. Injection

Most common injection is SQL injection. It's shocking how this is still an issue in this day and age.

- There is a form on a website
- Malicious user enters some SQL statements instead of the expected entry
- The user input isn't correctly sanitised/escaped, so the malicious SQL is executed

This results in:

- The user retrieving more data than they are actually allowed to see. They mayu use this for further exploits or perhaps even sell it.
- They may cause damage, e.g. delting/dropping tables...or updating data.

## 2. Broken Authentication

This is where an attacker gains access to the site because of some weakness with authenticaiton.

> Note - usig a service like Auth0 can help with *some* these sorts of issues, but must ensure it is properly configured. I have some experience with Auth0 so will reference it.

Some of the attacks are:

- Credential stuffing - taking a load of known username and passwords (from a previous attack, possibly purchased on dark web or from a public data dump) and brute forcing them on your site. 
  - I think Auth0 has ability to warn if a user is using credentials that have been in a data breach
  - [Have I been Pwned](https://haveibeenpwned.com/) - A good source for seeing some data breaches. Can also enter your email addresses to see if your details have been leaked in a breach.
- Brute force - no protection in place to stop a brute force attack
- Permits default, weak, or common passwords. 
  - [Top 10000 worst passwords](https://github.com/danielmiessler/SecLists/tree/master/Passwords)
  - I think there is an option in Auth0 to stop ensure strong passwords, and to prevent common passwords being used.
- Weak or ineffective password recovery
  - Don't use knowledge based account recovery, it's too easy to get details. I think there is a stat like 60% of people get their knowledge based recovery questions wrong the first time. `Todo - look that up`
- Not hasing password to standards
- Missing or poorly implemented multi-factor authentication (MFA)
- Exposes session IDs in url
  - I think there was some article before where somebody posted a url on twitter and everybody got access to their account. `Todo - look that up`
  - At a previous company one of the applications that managed user training and other information had sessionIds in url. My boss sent me a link for a `Declaration` that I had to read and agree to...I was logged in as him and could see details on other users that I shouldn't of been able to. #fail
- Does not rotate session Ids after successful login
- Session IDs not properly invalidated on logout or a period of inactivity. 

## 3. Sensitive data exposure

Make sure sensitive data is protected.
Things like

- Not having end-to-end encryption with TLS
- Not having encrypted sensitive data on service buses. All traffic to be HTTPS no mixes!
- Never store sensitive data in clear text
- Make sure we don't use any old or weak cryptographic algorithms, things that could be cracked with GPUs pretty quickly
- etc.

Careful of things like

- Man in the middle attacks. 
  - I think there was state-wide man in the middle at one point somewhere `Todo: Lookup if my memory is correct`
  - There are dangers of connecting to random wifi. 
  - Make sure TLS everywhere!!!

## 4. XML External Entities

This is basically where people can enter malicious XML to try and get data, probe system, cause a denial of service, or some other malicious behaviour.

Where possible try and use JSON.

> Probably need to do more reading on this if you work with SOAP or XML

## 5. Broken Access Control

This is where users get around access control, to access information or functionality that they shouldn't be able to.

- Users bypassing access control checks by changing HTML or the HTTP calls.
- Allow a user to change their primary key, so they get access to another users data.
- A user managing to elevate their privelages to 
- etc.

## 6. Security Misconfiguration

Basically any configuration that leads to exploits.

Things like

- Showing detailed Exceptions in stack traces - this may leak details which could lead to an attack
- Not changing default passwords...I think there was a case that an old version of WordPress had a default admin password which lots of people didn't change leading to widespread hacks
- Leaving default test apps in code with known vulnerabilites, giving atackers an in
- Not stoppping users from being able to browse files on the server
- Not changing default permissions, meaning might be able to access things that shouldn't
- etc.


## 7. Cross-Site Scripting (XSS)

### Reflected XSS

Website showing unvalidated and unescaped HTML or Javascipt...I think this is more akin to a dodgey link (perhaps from an e-mail impersonating your company)...it takes you to the genuine website but will show injected HTML so you might think they are genuine for that site... or run some malicious scripts, etc.

`http://ecriep.com?q=<script type="text/javascript">alert('XSS'); </script>.`

## Stored XSS

The application or API stores some unsanitsed/unescaped HTML or Javascript, so that when user opens up the page it will run.

E.g. If a customer added some malicious code on a estate agent listing, when someone views the listing this code could be executed.

Back in 2011 at a previous company We used an expenses systemwhere you could do this type of injection. Just for fun a ran a `console.log('XSS PWNED')` or something like that and it accepted the input and ran haha #fail. Slightly concerning when they had my bank details :P I did report it to them.

## DOM XSS

`http://www.ecriep.com/proucts.html#main=<script>SomeFunction(somevariable)`

## 8. Inseure Deserialisation

E.g. an attacker changing json to elevate their privelages from `User` to `Admin`

etc.

## 9. Using components with known vulnerabilities

Make sure everything is upto date and not using any components with known vulnerabilities.

- Make sure to update

## 10. Insufficient Monitoring and Logging

Attackers rely on the fact that we don't have very good monitoring and logging so they have plenty of time to make their attack, not raising any suspicious activiity or giving us a chance to respond.

## References

- My own experience
- [OWASP Top 10 2017](https://www.owasp.org/images/7/72/OWASP_Top_10-2017_%28en%29.pdf.pdf)
- [Have I been Pwned](https://haveibeenpwned.com/)
- [Top 10000 worst passwords](https://github.com/danielmiessler/SecLists/tree/master/Passwords) 