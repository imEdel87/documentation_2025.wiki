[Link do narzędzia](https://docs.python.org/3/library/pydoc.html)
# Instalacja
To narzędzie jest dostępne jako moduł do instalacji z managera pakietów `pip` przez twórców Python'a <br />
`pip install pydoc` <br />
`python3 -m pip install pydoc`
## Użycie
Gdy moduł pydoc jest zarejestrowany jako aplikacja w systemie opercyjnym: <br />
`pydoc -w MojaKlasa`<br />
`pydoc -w MojModul/MojaKlasa`<br />

Gdy moduł nie jest rozpoznawalny jako aplikacja dostępna w systemie: <br />
`python3 -m pydoc -w MojaKlasa`<br />
`python3 -m pydoc -w MojModul/MojaKlasa`