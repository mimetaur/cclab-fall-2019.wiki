This URL: https://github.com/mimetaur/cclab-fall-2019/wiki/Module-03:-Week-03

## Lecture and Review
### Review: Synthesis
* Why so much emphasis on sound synthesis?
* Oscillators
* Filters
* Amplifiers
* Envelopes
* LFOs

### Live code in SuperCollider
* [Download SuperCollider](https://supercollider.github.io/download)

Once you have SuperCollider installed, open up a new document and type this code:
```ruby
s.boot;

x = {SinOsc.ar}.play;

x.free;
```