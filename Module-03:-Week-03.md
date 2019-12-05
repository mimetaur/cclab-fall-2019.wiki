This URL: https://github.com/mimetaur/cclab-fall-2019/wiki/Module-03:-Week-03

## Lecture and Review
### Some contemporary electronic artists using generative techniques
* [Pita](https://pitaemego.bandcamp.com/album/get-on)
* [Topdown Dialectic](https://peakoil.bandcamp.com/track/a1-4)
* [Vladislav Delay](https://vladislavdelay.bandcamp.com/album/multila-2)

### Review: Synthesis
* We'll be using these tools in SuperCollider today
* Oscillators
* Filters
* Amplifiers
* Envelopes
* LFOs

### Live code in SuperCollider

[Download SuperCollider](https://supercollider.github.io/download)

Once you have SuperCollider installed, open up a new document and type this code:
```ruby
s.boot;

x = {SinOsc.ar}.play;

x.free;
```