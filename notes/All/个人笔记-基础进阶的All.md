# Hex转ASCII

```python
h = "0x5850557B67616C66"
s = bytes.fromhex(h.removeprefix("0x")).decode("utf-8")[::-1]
print(s)
```

