# Tiny Deity (working title)

A small VR god game prototype for Meta Quest, built with three.js and WebXR.
You look after a tiny planet and win its villagers over with rain, sunshine,
lightning, meteors, a hand that lifts and throws them, and new huts for your
followers. Grow your following through three ages until they raise a temple
in your honor.

## Play

Open the GitHub Pages link for this repo in the Meta Quest Browser and tap
**Enter VR** (or **Mixed reality** on Quest 3 for passthrough). It also plays
in a desktop browser with a mouse.

## Controls

- **Quest controllers:** trigger uses the current power, grip and drag turns
  the world, thumbstick spins it, A/X and B/Y switch powers, pressing the
  thumbstick recenters.
- **Hand tracking:** point and pinch to use a power, pinch the orbs below the
  planet to switch powers, and pinch empty ground with the Hand to turn the world.
- **Desktop:** left mouse uses the power, right drag turns the world, scroll
  zooms, keys 1 to 6 pick a power. The page has a music on/off button.

## Powers

1. **Hand:** pick up a villager and hold them to win them over, or throw them.
2. **Rain:** waters fields and soaks wanderers until they join you.
3. **Lightning:** costs 5 faith; a near miss impresses people, a direct hit does not.
4. **Hut:** costs 25 faith and brings a field and two new followers.
5. **Sun** (unlocks in Age 2): ripens crops, warms wanderers, and followers
   bask in it for faith. Shine it where it just rained to make a rainbow.
6. **Meteor** (unlocks in Age 3): costs 30 faith. The blast throws people
   around and awes everyone nearby, even doubters.

## Ages and goals

Each age has three goals, shown on the page and on the panel above the planet
in the headset. Finishing an age unlocks the next power.

1. **Age of Wonder:** win 10 followers, raise 3 huts, bring in 5 harvests.
2. **Age of Plenty:** topple the stone idol, make a rainbow, win 18 followers.
3. **Age of Legend:** win 25 followers, raise 6 huts, gather 150 faith.

After the third age your followers raise a temple, and a win screen shows your
time and stats. You can keep playing afterwards with every power open.

## The stone idol

In Age 2 a stone idol rises on the far side of the planet, with doubters
around it. While it stands, doubters ignore near misses and warm sunshine,
take longer to win over by hand, and it slowly draws in new wanderers.
Topple it with three lightning hits, a meteor, or by throwing villagers at it.

Everything is in `index.html`; three.js loads from the jsDelivr CDN.
