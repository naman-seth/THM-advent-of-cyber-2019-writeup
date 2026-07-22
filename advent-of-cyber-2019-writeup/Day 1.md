# Day 1

[Supporting material](https://docs.google.com/document/d/1PHs7uRS1whLY9tgxH1lj-bnEVWtXPXpo45zWUlbknpU/edit?usp=sharing)

After open http://<your_machines_ip>:3000, we get the following page

<img width="1391" height="509" alt="image" src="https://github.com/user-attachments/assets/e2f2864d-adac-4b40-8473-29d22c30c847" />

## Task 1

 **What is the name of the cookie used for authentication?**

For this, we have to create an account first. 

After creating the account an login using it, we open dashboard

<img width="1918" height="797" alt="image" src="https://github.com/user-attachments/assets/2f4e68b2-ea5f-419e-b9b6-340c102fd609" />


To check cookies we can either right click to Inspect element or use [Burp Suite](https://portswigger.net/burp/downloads). In this case Inspect element is enough.

<img width="1671" height="276" alt="image" src="https://github.com/user-attachments/assets/e4c78fab-7055-44eb-bb0f-f2e83ec84b4a" />


## Task 2

**If you decode the cookie, what is the value of the fixed part of the cookie?**

After running cookie value through [Base64.guru](https://base64.guru), fixed part of cookie can be identified

<img width="1620" height="765" alt="image" src="https://github.com/user-attachments/assets/6bbbfe79-7588-4aa9-9bac-42efb2572cb8" />

## Task 3
**After accessing his account, what did the user mcinventory request?**

Just replace non-fixed part of cookie with `mcinventory` in value to access the account

<img width="1345" height="607" alt="image" src="https://github.com/user-attachments/assets/022f1ae0-5439-4b18-8a96-878eb3f60952" />

<img width="1239" height="904" alt="image" src="https://github.com/user-attachments/assets/bc2e5f6f-1fc4-44b5-ae01-0fe75d812d56" />
