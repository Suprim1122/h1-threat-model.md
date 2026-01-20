# h1 Should Tero Wear a Helmet?

**Student:** Suprim Karki

**Course Code:** Information Security - ICI002AS2AE-3006

## x) Summaries

### 1. Threat Modeling Manifesto
* **Summary:** This article says threat modeling is about asking "Four Key Questions":
    1. What are we working on?
    2. What can go wrong?
    3. What are we going to do about it?
    4. Did we do a good enough job?
* **My Idea:** I think the hardest question is "What can go wrong?" because you have to think like a criminal.

### 2. World's Shortest Threat Modeling Course (Shostack)
* **Summary:** Adam Shostack teaches a method called **STRIDE** to find security problems. STRIDE stands for **S**poofing, **T**ampering, **R**epudiation, **I**nformation Disclosure, **D**enial of Service, and **E**levation of Privilege.
* **My Idea:** I think "Spoofing" (pretending to be someone else) is the most common threat for regular people.

### 3. OWASP Threat Modeling Cheat Sheet
* **Summary:** This guide explains that we should use "Data Flow Diagrams" to visualize where data is going. It also warns that we must "rank" our risks (High/Medium/Low) so we don't waste time fixing unimportant things. It also lists four ways to handle a risk: Mitigate, Eliminate, Transfer, or Accept.
* **My Idea:** I agree that ranking risks is important because a company cannot fix everything at once.

### 4. Darknet Diaries Podcast: Episode 86 (LinkedIn)
* **Summary:** In 2012, a hacker broke into LinkedIn and stole millions of usernames and passwords, which were then sold to other criminals on the black market.
* **Lesson:** I learned that even huge companies get hacked, so we should never use the same password for different websites.

## a) Security Hygiene
Here are 3 rules everyone should follow:
* **Turn on 2-Factor Authentication (MFA):** This stops hackers even if they steal your password.
* **Update your computer:** Updates fix security holes that hackers already know about.
* **Use a Password Manager:** Don't use the same password twice; let an app remember them for you.

## b) Threat Model: "Suprims Cafe"
**1. What are we building?**
Suprims Cafe is a modern coffee shop. We have a digital cash register (iPad) and we offer free WiFi to our customers.
* Diagram: Customer -> Free WiFi -> Internet -> Store iPad -> Payment Cloud.

**2. What can go wrong?**
* **WiFi Hacking:** A hacker could sit in the cafe, connect to the Free WiFi, and try to hack the customers laptops.
* **Payment Theft:** A hacker could try to hack the Store iPad to steal credit card numbers when people buy coffee.

**3. What are we going to do about it?**
* **Separate Networks:** We will create two different WiFi networks. One for "Guests" and a secure, password-protected one for the "Store iPad."
* **Updates:** We will set the iPad to update automatically every night so it stays secure.

**4. Did we do a good enough job?**
* We will check our router logs once a month to see if there is any weird activity on the network.

## Sources
* Braiterman et al. (2020). Threat Modeling Manifesto.
* Shostack, A. (2022). World’s Shortest Threat Modeling Course.
* OWASP CheatSheets Series Team. (2021). Threat Modeling Cheat Sheet.
* Darknet Diaries Podcast, Episode 86.
