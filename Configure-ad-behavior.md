# [Configure ad behavior](https://github.com/devblook/miniannouncer/wiki/)

Complete configuration on the control of advertisements

```yaml
announcer:
  enable: true
  type: loop
  loops: 1
  interval: 10
```

Table:
1. [Enable](#Enable)
2. [Types](#Types)
3. [Loops](#Loops)
4. [Interval](#Interval)


### [Enable]()

Choose whether to enable or disable running advertisements, this can also be done with the command: `/ma toggle`

```yaml
announcer:
  enable: true
```

### [Types]()

Apply the type of ad that actually controls how each ad is repeated, they are found:

* `loops`: Repeated in sequence with the order in the list with a defined number of repetitions
* `simple`: Repeated in sequence with the order in the list
* `random`: Displays ads randomly
* `single`: Only the first announcement will be repeated

```yaml
announcer:
  type: loop
```
### [Loops]()

As the [type](#Type) of ad `loop`, it is the number of repetitions that an ad will have in that linear frequency of ads.

```yaml
announcer:
  loops: 1
```
### [Interval]()

The frequency at which each advertisement will be repeated, determined in seconds

```yaml
announcer:
  interval: 10
```