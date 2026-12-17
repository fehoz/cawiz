# cawiz examples

Worked examples for cawiz: each one shows a small input with a crc fix problem and the exact report it produces.

## Example 1

```
$ cawiz sample1.txt
cawiz: digest 1: warn (crc fix)
```

Exit status: 1.

## Example 2

```
$ cawiz sample2.txt
cawiz: digest 2: ok (crc fix)
```

Exit status: 0.

## Example 3

```
$ cawiz sample3.txt
cawiz: digest 3: fix (crc fix)
```

Exit status: 1.

