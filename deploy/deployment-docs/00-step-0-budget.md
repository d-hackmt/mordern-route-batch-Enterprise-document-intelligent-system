# Step 0. Budget (the money alarm)

[Back to start](README.md) · Next: [Step 1. IAM](01-step-1-iam.md)

## What is it?

AWS charges you for what you use, like an electricity meter.
A **budget** is an alarm on that meter. You say "warn me at 5 dollars", and AWS emails you when you get close.

It does **not** stop anything. It only tells you.

## Why do we do it first?

Because mistakes cost money. If you forget to switch the app off after the class, it keeps running day and night. The alarm tells you before the bill gets big.

## What happens if we skip it?

- A forgotten app runs for weeks.
- You only find out when the card is charged.
- Nobody warns you.

## How it works

```mermaid
flowchart LR
    Use["⚙️ App runs on AWS"] --> Meter["🧮 AWS counts the cost"]
    Meter --> Check{"Cost close to<br/>5 dollars?"}
    Check -- no --> Meter
    Check -- yes --> Mail["📧 Email to you"]
    Mail --> You["👩‍💻 You check and<br/>switch things off"]
```

## What we set

| Setting | Value |
| --- | --- |
| Type | Monthly cost budget |
| Amount | 5 dollars |
| Alert goes to | your email |

## Remember

- The budget is free. Keep it even after the class.
- It warns you, but it does not switch anything off. You still have to do [Step 7](07-step-7-cleanup.md).
