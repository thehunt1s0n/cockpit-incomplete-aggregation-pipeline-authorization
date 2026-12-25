#  Broken Access Control: incomplete aggregation-pipeline authorization





## Summary

Broken Access Control: incomplete aggregation-pipeline authorization in /api/content/aggregate/{model} allows a read-scoped API key to exfiltrate arbitrary collections (password hashes, API keys, 2FA secrets) - MongoDB backend

## Disclosure & Acknowledgment

An email reporting this vulnerability was sent to the Cockpit developers on November 11, 2026, following the project's [Security Policy](https://github.com/Cockpit-HQ/Cockpit/security).

The issue was subsequently remediated by the developer. However, I was not credited or acknowledged as the vulnerability finder.

Proof:

![Evidence2](evidence/image8.png)


## Walkthrough

Create two collections
Left sidebar → Content → Create content (or the +) → choose type Collection:
  • posts: add one field (name title, type Text) → Save model.
  • secrets: same thing, one text field → Save model.


Add a published entry to each
Open posts → Create entry → type anything in title. Make sure the state is Published (toggle/dropdown usually top-right — the endpoint forces _state: 1, so a draft won’t show). Save. Repeat for secrets.

![Image1](evidence/image1.png)

Create the low-privilege role
Settings → Roles → Add role:
  • Name: reader
  • In the permissions list, tick read on posts only (often shown as content/posts/read). Leave secrets unticked.
  • Save.


![Image1](evidence/image2.png)

![Image1](evidence/image3.png)


Mint the attacker API key
Settings → API → Add key:
  • Name: attacker
  • Role: reader
  • Save, then copy the key string.


![Image1](evidence/image4.png)

Run the automated script:

```
└─$ python3 exploit3_mongodb.py localhost 8081 API-2d5e5eb2406d581c91be7eecc5e92ca575a9eb47
```

![Image1](evidence/image5.png)
