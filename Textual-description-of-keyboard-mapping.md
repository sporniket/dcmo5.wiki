> Implement format using json. 
>
> json libraries with compatible licenses : 
> * https://wiki.gnome.org/action/show/Projects/JsonGlib?action=show&redirect=JsonGlib (LGPL 2.1)
> * https://github.com/skeeto/pdjson (Public Domain)
> * https://github.com/thestr4ng3r/nxjson (GPL 3)

# Principles

* There is a default mapping (_layer 0_) that maps a scancode to the MO5 scancode.
* There is supplemental mappings, that maps shifted / altgred / altgr-shifted keys to the MO5 scancode (_layer 1_/_layer 2_/_layer 3_ resp.). When the mapping is "-1" for the key, the default mapping is used.

# Technical details

## A full mapping in-memory 
```c
struct KeyMapping {
int8_t layer0,
int8_t layer1,
int8_t layer2,
int8_t layer3,
}

static KeyMapping GlobalKeyMap[SDL_NUM_SCANCODES] ;
```

## Loading a mapping 

```c
resetMapping(GlobalKeyMap) --> reset all the mapping to {-1,-1,-1,-1}
openFile("the mapping file")
  for each layer
    count and parse each value --> {valueCount (0..64=MO5 scancode), scancode(hex value 2 bytes)}
      if scancode == -1 && ! layer0
        GlobalKeyMap[scancode].layerX = GlobalKeyMap[scancode].layer0
      else 
        GlobalKeyMap[scancode].layerX = valueCount     
```


# Stub file

This file sums up the mapping between the MO5 scancode and the key that it is mapped to, and prefill the supplémental layers with -1 (replace the `x` placeholder by the actual scancode

```shell
# Format de mapping clavier
name=Bepo Mapping
model=mo5

# key without modifier / default mapping
begin layer 0 
#N, EFF, J, H, U, Y, 7, 6
#,, INS, K, G, I, T, 8, 5
#., DEBUT, L, F, O, R, 9, 4
#@, CDROITE, M, D, P, E, 0, 3
#Espace, CBAS, B, 5, /, Z, -, 2
#X, CGAUCHE, V, Q, *, A, +, 1
#W, CHAUT, C, RAZ, ENTRÉE, CNT, ACC, STOP
#Shift, Basic, , , , , , 
end

# key with SHIFT, -1 to keep default
# Essentially, this is to map symbols to what the user would type on a modern computer/os/keyboard.
begin layer 1
#N, EFF, J, H, U, Y, ', &
-1, -1, -1, -1, -1, -1, x, x
#<, INS, K, G, I, T, (, %
x, -1, -1, -1, -1, -1, x, x
#>, DEBUT, L, F, O, R, ), $
x, -1, -1, -1, -1, -1, x, x
#^, CDROITE, M, D, P, E, `, #
x, -1, -1, -1, -1, -1, x, x
#Espace, CBAS, B, 5, ?, Z, =, "
-1, -1, -1, -1, x, -1, x, x
#X, CGAUCHE, V, Q, :, A, ;, !
-1, -1, -1, -1, x, -1, x, x
#W, CHAUT, C, RAZ, ENTRÉE, CNT, ACC, STOP
-1, -1, -1, -1, -1, -1, -1, -1
#Shift, Basic, , , , , , 
-1, -1
end

# key with ALTGR, -1 to keep the default
# Essentially, this is to map symbols to what the user would type on a modern computer/os/keyboard.
begin layer 2
#N, EFF, J, H, U, Y, ', &
-1, -1, -1, -1, -1, -1, x, x
#<, INS, K, G, I, T, (, %
x, -1, -1, -1, -1, -1, x, x
#>, DEBUT, L, F, O, R, ), $
x, -1, -1, -1, -1, -1, x, x
#^, CDROITE, M, D, P, E, `, #
x, -1, -1, -1, -1, -1, x, x
#Espace, CBAS, B, 5, ?, Z, =, "
-1, -1, -1, -1, x, -1, x, x
#X, CGAUCHE, V, Q, :, A, ;, !
-1, -1, -1, -1, x, -1, x, x
#W, CHAUT, C, RAZ, ENTRÉE, CNT, ACC, STOP
-1, -1, -1, -1, -1, -1, -1, -1
#Shift, Basic, , , , , , 
-1, -1
end

# key with SHIFT + ALTGR
# Essentially, this is to map symbols to what the user would type on a modern computer/os/keyboard.
begin layer 3
#N, EFF, J, H, U, Y, ', &
-1, -1, -1, -1, -1, -1, x, x
#<, INS, K, G, I, T, (, %
x, -1, -1, -1, -1, -1, x, x
#>, DEBUT, L, F, O, R, ), $
x, -1, -1, -1, -1, -1, x, x
#^, CDROITE, M, D, P, E, `, #
x, -1, -1, -1, -1, -1, x, x
#Espace, CBAS, B, 5, ?, Z, =, "
-1, -1, -1, -1, x, -1, x, x
#X, CGAUCHE, V, Q, :, A, ;, !
-1, -1, -1, -1, x, -1, x, x
#W, CHAUT, C, RAZ, ENTRÉE, CNT, ACC, STOP
-1, -1, -1, -1, -1, -1, -1, -1
#Shift, Basic, , , , , , 
-1, -1
end
```
