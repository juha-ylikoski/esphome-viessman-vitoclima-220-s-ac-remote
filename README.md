# Viessmann vitoclima 220-S IR remote

This repo contains circuit drawing and [ESPHOME config](https://esphome.io/) for control of Viessman vitoclima 220-S air conditioner.



## HW BOM

- Arduino nano ESP32 (or anything else supported by esphome)
- IR led 940nm TSAL6200
- IR receiver 38kHz TSOP38438
- 10k resistor
- 2x 14R resistor
- usb c power supply



## Wiring

Wiring was done according to following drawing:

![wiring](./wiring.svg)


## Configuration

AFAIK everything else but swing works with following esphome config [esphome config][./ac-remote.yaml]

