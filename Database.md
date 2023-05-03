# User

És un model que hereta d'AbstractUser i afegeix un camp last_login addicional per registrar l'última vegada que l'usuari va iniciar sessió al lloc web. També té un mètode get_all_actions que recupera les últimes 10 accions realitzades per qualsevol personatge pertanyent a l'usuari.
Season

# Season
És un model que registra la temporada del joc amb detalls com el moment en què comença i acaba, el temps entre recàrregues, l'última data i hora de recàrrega. També té un mètode time_until_next_recharge que calcula quant de temps falta per a la propera recàrrega.
Character

# Character
És un model que registra a cada personatge en el joc, incloent el seu propietari (l'usuari que el va crear), la temporada en la qual es troba, el seu àlies/nickname, els punts de vida, mana, nivell i experiència.
Action

#Action
És un model que representa les accions que poden realitzar els personatges en el joc. Té un nom, una categoria (defensiva, ofensiva o passiva), punts de mana necessaris, taxa d'èxit, experiència guanyada, dany infligit i salut restaurada.
ActionLog

# ActionLog
És un model que registra cada acció realitzada per un personatge en el joc, qui la va realitzar, a qui es va dirigir, l'acció específica, si va tenir èxit i el moment en què es va dur a terme.
Log

# Log
És un model que registra els registres de diferents tipus de missatges (informació, advertiment, error, fatal o SQL) juntament amb la data i hora actual, l'usuari que els va generar, un missatge en si mateix i, opcionalment, un document i un número de línia.