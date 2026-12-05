# Fridgy 🧊

**Dinner from what's already on your shelf.**

A prototype app for students in Berlin flatshares (WGs) who have one shelf in a shared fridge and decide what to eat at 9pm. Tap what's on your shelf, see what you can cook tonight, and how much you save compared with ordering the same dish.

**Try it:** https://sabrinapg.github.io/fridgy/

![Fridgy preview](preview.png)

## What it does

- **Tonight's picks:** dinners ranked by what you already have, with "use soon" food first
- **€ saved:** cooking at home vs ordering the same dish, tracked per month
- **Step-by-step cooking mode**
- **Simple swaps:** no spinach? Frozen spinach or any greens
- **Diet, allergies and a daily calorie goal** (Mifflin–St Jeor)
- **Deals & stores:** pick your supermarkets, open the map
- **Spending:** groceries vs eating out, with bank CSV import

## Built with

One HTML file: plain HTML, CSS and JavaScript, no frameworks, no build step. Data stays in your browser (localStorage).

Built at the Claude Community Berlin workshop "Make it usable", December 2026, by turning an overloaded AI-generated app into one focused flow.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Honest notes

- Supermarket deals, prices and restaurant comparisons are sample estimates.
- The photo scan and chat features only work when the app is opened inside Claude, so they are hidden on this website.
