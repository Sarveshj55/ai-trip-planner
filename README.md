# AI trip planner

An interactive prototype of an AI planner for group trips, designed as a student concept for a travel booking site.

**Open the prototype:** https://sarveshj55.github.io/ai-trip-planner/

**Version with live AI answers:** https://claude.ai/artifact/QpZTBdcxWpauy8ggGuFJ6R

Designed by Sarvesh Jadhav.

## The idea

One person usually plans the trip for the whole group: they compare flights and stays, collect everyone's replies and work out who pays what. Here they tell the AI once and get a full group plan with the full cost, which they can still change part by part.

## Try this journey

1. On the first screen, type `Manali for 4 friends` and press Send.
2. Answer the questions: `From Delhi`, `10 to 14 Feb`, `20000 each`.
3. Press **Make my plan** and compare the four packages.
4. Choose one. In the live plan, swap the flight, hotel or cab, or add and remove stops.
5. Press **Share with friends**, then **Show samples** to fill in the friends' replies.
6. Continue to **Payment**, where each person can pay or one person can pay for all.

To see what happens when something goes wrong, press **Hi Rahul** at the top right, then **Try a situation**.

## What works here and what needs Claude

| | GitHub version | Claude version |
|---|---|---|
| Full journey, packages, swaps, sharing and payment screens | Yes | Yes |
| Answers to common questions | Yes, from built-in rules | Yes |
| Free-form AI answers | No | Yes, and it may ask you to sign in to Claude |
| Voice input | Demo only | Yes, where the browser allows it |

## Run it on your computer

Download the repo and open `index.html` in a browser. There is nothing to install.

- `index.html` holds the whole prototype: HTML, CSS and JavaScript, with no framework.
- `p/` holds the photos.

## How AI was used

- **In the build:** the prototype was built with Claude.
- **In the product:** in the Claude version, AI answers the questions that the built-in rules cannot. Prices always come from the page, never from the AI.

## Please note

- This is a student design concept. It is not made by, or connected with, MakeMyTrip.
- Plan prices, names and hotels are samples. Nothing is booked and no payment is taken.
- The main place and hotel photos, and the package prices marked as seen on MakeMyTrip, come from MakeMyTrip pages viewed on 23 December 2026. They belong to their owners and are used here only to show the concept.
- The other photos are from Wikimedia Commons, cropped and made smaller. To see each photographer and licence, press **Hi Rahul**, then **Photo credits**.
- No open-source licence is given, because the photos belong to other people.
