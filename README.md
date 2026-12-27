# Fishtank for cats

A tablet aquarium for cats. Fish swim past, paws tap them, the score goes up.

It is a plain web app with no build step or dependencies: `index.html` is the whole game.

## Run it

    python3 -m http.server 8000

Then open `http://<your computer's address>:8000` on the tablet.

To install it with its own icon and offline play, host the folder over HTTPS
(GitHub Pages works), open it on the tablet and choose **Add to Home Screen**.

## Points

| Animal | Points |
| --- | --- |
| Yellow tang, clownfish, minnow | 1 |
| Blue tang, angelfish, light bug, garden eel, mousefish, flying fish, shrimp | 2 |
| Pufferfish, crab | 3 |
| Golden fish | 5 |

In Aquarium mode, every 25 points brings in a shoal of minnows.

## Games

**Sound hunt** (the default) goes quiet, makes a noise in one hiding place, then sends
out the small animal that made it. Sounds are synthesised in the browser and come from
the matching side of the screen. The game counts which sounds bring a paw and plays
those more often. It does the same for the ways prey runs (the `MOVES` table):
zigzags, tight circles, bouncing off the glass, scribbling on the spot and dashes.
A swat at where the prey was up to 0.2 seconds ago still counts. You can add a recording of your voice, which is stored only in the
browser. **Aquarium** is the calmer tank with bigger fish.

## Behaviour

Nothing swims off the edge of the screen, so a cat has no reason to look for it under
the tablet. Animals come out of the castle door or holes in the sand and escape back
into them. A paw that stays down pins its catch until it lifts (five seconds at most).

## Tuning

Animals live in the `KINDS` table in `index.html`: size, speed, points, colours and
how often each appears.
