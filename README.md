# Kakou

An original fighter for MUGEN, Ikemen GO and [OpenKakutou](https://github.com/openkakutou): a training robot in orange and
white, and a second colour in blue and white.

`kakou/` is the character: copy that folder into `chars/`. Checked in Ikemen GO v1.0.0.

Kakou is made with the assistance of AI: the 3D model comes from an image-to-3D service (Meshy), the poses, the moves and
the rules were written with an AI assistant (Claude) and are reviewed by a person.

Every move is in [`doc/animations`](doc/animations/README.md), every picture with its number in [`doc/sheets`](doc/sheets).

<img src="doc/animations/0-stance.gif" width="24%" title="stance">
<img src="doc/animations/20-walk.gif" width="24%" title="walk">
<img src="doc/animations/100-sprint-loop-rig.gif" width="24%" title="sprint loop rig">
<img src="doc/animations/191-intro.gif" width="24%" title="intro">
<img src="doc/animations/200-jab.gif" width="24%" title="jab">
<img src="doc/animations/210-cross.gif" width="24%" title="cross">
<img src="doc/animations/220-strong-punch.gif" width="24%" title="strong punch">
<img src="doc/animations/1000-fire.gif" width="24%" title="fire">
<img src="doc/animations/230-low-kick.gif" width="24%" title="low kick">
<img src="doc/animations/240-middle-kick.gif" width="24%" title="middle kick">
<img src="doc/animations/250-high-kick.gif" width="24%" title="high kick">
<img src="doc/animations/1200-counter.gif" width="24%" title="counter">
<img src="doc/animations/1451-drone-hover.gif" width="24%" title="drone">
<img src="doc/animations/1452-drone-shoot.gif" width="24%" title="drone shoots">
<img src="doc/animations/1510-palm.gif" width="24%" title="shield bursts">
<img src="doc/animations/1600-air-kick.gif" width="24%" title="diving kick">
<img src="doc/animations/420-uppercut.gif" width="24%" title="uppercut">
<img src="doc/animations/450-sweep.gif" width="24%" title="sweep">
<img src="doc/animations/620-air-hammer.gif" width="24%" title="air hammer">
<img src="doc/animations/650-air-kick.gif" width="24%" title="air kick">

`kakou/kakou-3d.def` is Kakou in 3D, for OpenKakutou only: the same moves, times, hit boxes and two colours, with the model
in place of the pictures of the body. The effects, the drone and the portraits stay pictures. Thrown by another character that shows it with its own numbers
(5000 to 5072), the 3D version shows its 2D pictures.

## Special moves

Six buttons, as in Street Fighter: x, y, z are the punches and a, b, c the kicks, each from the fast and weak to the slow
and strong. Facing right:

| Move | Command |
|---|---|
| Throw | forward or back + y or z, close to the enemy |
| Ball of energy | down, down-forward, forward + a punch: the stronger, the faster the ball |
| Counter | down, down-back, back + a kick, before a blow lands: turns it back |
| Drone | down, down-back, back + a punch: a drone comes and shoots once, twice or three times, the stronger the punch the more, and the shots left are written on the screen; a blow brings it down |
| Shield | down, down-forward, forward + a kick: a dome takes one blow, then bursts and throws the enemy back; a throw goes through it |
| Diving kick | down, down-forward, forward + a kick in the air: the stronger, the faster; Kakou bounces off the enemy |
| Taunts | start; down + start: the lights of the screen go out one after the other, Kakou's life bar, its power bar, the clock, then all the bars |
| Super | twice down, down-forward, forward + a punch, with a full level of power |

The normal moves, with the tick the blow lands on (60 a second) and the damage:

| | Light | Medium | Strong |
|---|---|---|---|
| Standing punch | jab: 4, 24 | cross: 7, 60 | low straight: 12, 98 |
| Standing kick | low kick: 5, 30 | front kick: 8, 62 | high kick: 12, 96 |
| Crouching punch | jab: 4, 22 | cross: 7, 56 | uppercut: 12, 86 |
| Crouching kick | kick: 5, 24 | long low kick: 8, 54 | sweep: 11, 80 |
| Air punch | punch, 28 | cross, 62 | two-fisted hammer, 92 |
| Air kick | knee, 30 | round kick, 64 | straight kick, 92 |

A light blow that lands goes on with another light one; a light or a medium one with a ball, the drone or the super. A strong one
goes on with nothing.

## Change it

| File | What it holds |
|---|---|
| `kakou/kakou.def`, `.cns`, `.cmd` | identity, rules of the moves, commands: written by hand |
| `kakou/kakou-3d.def` | the 3D version: the files of the 2D one, with `kakou-3d.air` and `kakou.glb` |
| `source/moves.json` | the poses of each move |
| `source/actions.json` | the pictures of each action, their times and their hit boxes |
| `source/effects.json` | the effects: which one of the Effekseer packs, its number here, its size and its ticks |
| `source/drone.json` | the pictures of the drone: how it leans and moves in each |
| `source/numbers.json` | the number of each picture on the review sheets, which never changes |
| `doc/` | the numbered sheets and the animated pictures, made again with every version |
| `kakou/kakou.sff`, `.air`, `.snd`, `kakou-3d.air`, `kakou.glb` | made from `source/` by `character-maker`, a tool of the project that is not public yet, never by hand (last made with v0.7.0) |

The `.sff`, the `.air` and the `.snd` are kept here so that every version can be played: the detailed 3D model
the pictures are drawn from and the model of the drone are not in the repository, `kakou.glb` is the light one of the 3D
version.

## Versions

The first public version is 0.6.0. A version is a tag and a section of `CHANGELOG.md`: patch for a picture or a rule corrected, minor for a new move, major
when matches recorded with the character no longer play the same on purpose.

## Licence

Kakou is given under [Creative Commons Attribution 4.0](LICENSE) (CC BY 4.0): play it, share it, change it, even in
something sold, as long as you credit it, for example "Kakou, by OpenKakutou (https://github.com/openkakutou/character-kakou)",
and say what you changed.

The 3D models of Kakou and of the drone were made by the project's owner with a paid Meshy account, whose terms
(section 3.2) give the output to its owner.

Two things in it come from others, who gave them away under CC0:

- the movements start from clips by Quaternius;
- the effects are made with [Effekseer](https://effekseer.github.io/), from packs by tktk, NEXT-SOFT+ and the Effekseer
  project. `source/effects.json` names the effect behind each number.

Thank you to them.
