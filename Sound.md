# Sound

[Français](Le-son) · **English**

Sound is off by default. The sound button turns it on or off, and the large **Set off** button in the boarding window turns it on along with the departure, unless the visitor turned it off on an earlier visit.

## Synthesised sounds

The puff of steam, the rolling and the rail clicks are not files: they are **synthesised** as PCM at start-up, from a fixed seed, then played in loops. Their playback rate and volume follow the train’s actual speed. The ends of the loops are smoothed to avoid clicks.

## Arriving at a station

A three-note whistle, also synthesised, announces each arrival. It sounds only once per arrival: the train has to leave the station before it can sound again.

## The valley echo

A stereo reverb, generated when sound is turned on, simulates the valley’s echo on the train sounds.

## The music

*Reverie* by Scott Buckley ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) accompanies the journey. It is only downloaded when sound is turned on and plays under the train sounds. See the [credits](https://github.com/john7440/portfolio-showcase/blob/main/CREDITS.md) (in French).

## A remembered choice

The site remembers the visitor’s choice in their browser. If they left the sound on, the button pulses gently when they come back and the sound resumes at their first click, tap or key press: browsers do not allow sound to start without a gesture. Turning the sound off is remembered the same way.

## Discretion

Everything goes quiet when the tab is hidden or the scene leaves the screen, and resumes when it comes back.
