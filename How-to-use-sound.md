## Installation of the 'Sound' package
````
Feature require: 'Sound'.
````

## Example
````
(AbstractSound noteSequenceOn: 
    PluckedSound default from: 
      #((c4 1 500) 
        (d4 1 500) 
        (e4 1 500) 
        (g4 1 500) 
        (a4 1 250)
        (a4 1 250) 
        (c5 1 500)
       ) 
) play

````

Source: http://wiki.squeak.org/squeak/152

## How to generate a 'WAV' file

````
(AbstractSound noteSequenceOn: FMSound flute2 from: #(
(e5 0.5 500)
(d5 0.5 300)
(c5 0.5 350)
(d5 0.5 300)
(e5 0.5 500)
(e5 0.5 300)
(e5 1.0 350)
(d5 0.5 400)
(d5 0.5 300)
(d5 1.0 330)
(e5 0.5 400)
(g5 0.5 300)
(g5 1.0 500)
)) storeWAVOnFileNamed: 'maryhadalittlelamb.wav'
````

And play it with

````
 (SampledSound fromWaveFileNamed: 'maryhadalittlelamb.wav') play
````
Source: http://wiki.squeak.org/squeak/152