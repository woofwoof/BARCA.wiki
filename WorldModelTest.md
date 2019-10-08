?- assertz(brain(world_model(detect('metal','2027')))).

true.

?- assertz(brain(world_model(detect('gas','2028')))).

true.

?- assertz(brain(world_model(detect('metal','2029')))).

?- assertz(brain(world_model(detect('gamma','2033')))).
true.

?- assertz(brain(world_model(detect('smoke','2045')))). true.

?- brain(world_model(detect(Substance,Time))).  
Substance = metal,
Time = '2027' ;

Substance = gas,
Time = '2028' ;

Substance = metal,
Time = '2029';

Substance = gamma,
Time = '2033';

Substance = smoke,
Time = '2045'.

?-