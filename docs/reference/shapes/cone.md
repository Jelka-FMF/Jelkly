# Stožec

Blok **stožec** vrne seznam lučk, ki so znotraj stožca, podanega s središčem,
polmerom osnovne ploskve, višino in dvema rotacijama.

```sig
shapes.cone(0, 0, 50, 0, 270, 20, 60)
```

## Parametri

* **x0**: X-koordinata središča stožca.
* **y0**: Y-koordinata središča stožca.
* **z0**: Z-koordinata središča stožca.
* **psi (prva rotacija)**: Rotacija stožca okoli `z` osi (v stopinjah).
* **ksi (druga rotacija)**: Rotacija stožca okoli `y` osi (v stopinjah).
* **r (polmer)**: Polmer osnovne ploskve stožca.
* **h (višina)**: Višina stožca.

<!---->

* **lights**: Seznam lučk, ki jih želite preveriti. Če ni podan, se uporabijo vse lučke na jelki.

Če sta rotaciji nastavljeni na 0, je stožec v ležečem položaju z osjo vzdolž `x` osi. Vrh stožca je na negativni strani osi, osnovna ploskev pa na pozitivni.

## Vrne

* Seznam lučk znotraj stožca.

## Primer

Vzorec, ki nariše pokončen stožec na sredini jelke:

```blocks
basic.onFrame(function (frameNumber, timeSinceStart) {
    lights.resetLights(lights.getLights())
    lights.setLights(
        shapes.cone(0, 0, 50, 0, 270, 20, 60),
        colors.rgbColor(0, 0, 255)
    )
})
```
