# Energy Eigenvalue Calculator

> A Tkinter app that calculates and plots the energy levels of an electron in a one-dimensional box.

Enter a quantum number *n* and the app shows the energy of levels *n*, *n+1* and *n+2*, then plots them.

## The physics

For an electron in a box of width *L*:

`E = n² h² / (8 m L²)`

With *L* = 1 Å this is about 37.6 × n² eV. The program uses the constant 37.68.

## Files

- `source.py` - start screen that asks for an access code
- `main.py` - main menu
- `prototype.py` - energy calculator and graph
- `graph.py` - plots values you type in
- `search.py`, `video.py` - web and YouTube search
- `wrong.py` - shown when the access code is wrong
- `name.py` - short formula test

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/DURKESH-KUMAR-PHYSICS-PROJECT.git
cd DURKESH-KUMAR-PHYSICS-PROJECT
```

```bash
pip install matplotlib pywhatkit
python prototype.py
```
Run `python source.py` for the full app. The access code is checked in that file.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
