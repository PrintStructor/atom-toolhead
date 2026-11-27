# Klipper configuration

The complete configuration for a 6-tool VORON 2.4 with ATOM toolheads lives in
[klipper-toolchanger-extended → examples/atom-tc-6tool](https://github.com/PrintStructor/klipper-toolchanger-extended/tree/main/examples/atom-tc-6tool).

ATOM dock path used there:

```python
params_atom_dock_path: [
    {'y':9, 'z':1},              # approach
    {'y':8, 'z':0.5, 'f':0.5},   # verification point (tool presence is checked here)
    {'y':0, 'z':0.5},            # engage
    {'y':0, 'z':-10}             # park
]
```
