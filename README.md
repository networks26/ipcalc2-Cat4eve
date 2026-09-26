# Network Programming Lab #3 — IPv4 Subnet Calculator

In the previous labs you used tools such as `ipcalc`, `ping`, and `traceroute`. You also learned how an IPv4 address and a netmask are related, and how the network address is calculated with a bitwise AND operation.

For this lab you will turn that calculation into a small program.

Before starting, read the notes from class:

https://github.com/networks26/BBS/blob/main/2/ip2.txt

The important ideas are:

```text
network   = IP AND mask
broadcast = IP OR (NOT mask)
```

For this lab we only use prefixes `/1` through `/30`. `/31` and `/32` are useful in real networks, but they have special rules and are outside this exercise.

---

## Goal

Write a program that accepts an IPv4 address and a prefix length:

```sh
./ipcalc2 192.168.1.42 28
```

and prints:

```text
IP: 192.168.1.42
Netmask: 255.255.255.240
Network: 192.168.1.32
Broadcast: 192.168.1.47
First usable: 192.168.1.33
Last usable: 192.168.1.46
Usable hosts: 14
```

You do **not** need to write the command-line parser. Starter programs are provided.

---

## Task 1 — Calculate One Network by Hand

Given:

```text
IP:     192.168.10.77
Prefix: /27
```

IP address in binary:

```text
IP:
11000000.10101000.00001010.01001101
```

The `/27` mask in binary:

```text
Mask:
11111111.11111111.11111111.11100000
```

Apply bitwise AND:

```text
IP:       11000000.10101000.00001010.01001101
Mask:     11111111.11111111.11111111.11100000
          -------------------------------------------
Network:  11000000.10101000.00001010.01000000
```

Answers in decimal:

```text
Netmask:        255.255.255.224
Network:        192.168.10.64
Broadcast:      192.168.10.95
First usable:   192.168.10.65
Last usable:    192.168.10.94
Usable hosts:   30
```

Check:

```sh
ipcalc 192.168.10.77/27
```

---

## Task 2 — Choose a Programming Language

Chosen language: **Python**

Enter the directory:

```sh
cd python
```

Build:

```sh
make
```

Run:

```sh
make run
```

---

## Task 3 — Complete the Subnet Calculator

The inputs are:

```text
ip      = IPv4 address represented as 32 bits
prefix  = number of network bits
```

The program calculates:

```text
mask
network
broadcast
first usable address
last usable address
number of usable hosts
```

### Questions

1. If the prefix is `/28`, how many host bits are there?

```text
32 - 28 = 4 host bits
```

2. How can you create a 32-bit value with 28 leading `1` bits?

```text
11111111.11111111.11111111.11110000
```

In decimal:

```text
255.255.255.240
```

3. Which bitwise operation gives the network address?

```text
IP AND mask
```

4. Which bits must be set to `1` to obtain the broadcast address?

All host bits must be set to `1`.

```text
broadcast = network OR (NOT mask)
```

5. Why is the first usable address `network + 1`?

The network address identifies the subnet itself and cannot normally be assigned to a host. Therefore the next address is the first usable address.

6. Why is the last usable address `broadcast - 1`?

The broadcast address is reserved for broadcasting to all hosts on the subnet, so the address before it is the last usable address.

7. Why is the normal usable-host calculation `2^(host bits) - 2`?

There are `2^(host bits)` total addresses. The network and broadcast addresses are reserved, so two addresses are subtracted.

```text
usable hosts = 2^(host bits) - 2
```

The Python calculations are:

```python
host_bits = 32 - prefix

mask = (0xFFFFFFFF << host_bits) & 0xFFFFFFFF
network = ip & mask
broadcast = network | (~mask & 0xFFFFFFFF)
first = network + 1
last = broadcast - 1
hosts = (1 << host_bits) - 2
```

After editing:

```sh
make
make run
```

---

## Task 4 — Test the Program

Show the test cases:

```sh
cat ../tests.txt
```

Run:

```sh
make test
```

Expected result:

```text
PASS: 192.168.1.42/24
PASS: 192.168.1.42/28
PASS: 10.0.17.201/20
PASS: 172.16.4.129/26
PASS: 212.34.250.14/28
PASS: 203.0.113.19/30
PASS: 130.10.20.30/1
```

---

## Task 5 — Verify with `ipcalc`

Test 1:

```sh
python3 ipcalc2.py 192.168.1.42 28
ipcalc 192.168.1.42/28
```

Result:

```text
IP: 192.168.1.42
Netmask: 255.255.255.240
Network: 192.168.1.32
Broadcast: 192.168.1.47
First usable: 192.168.1.33
Last usable: 192.168.1.46
Usable hosts: 14
```

Test 2:

```sh
python3 ipcalc2.py 172.16.4.129 26
ipcalc 172.16.4.129/26
```

Result:

```text
IP: 172.16.4.129
Netmask: 255.255.255.192
Network: 172.16.4.128
Broadcast: 172.16.4.191
First usable: 172.16.4.129
Last usable: 172.16.4.190
Usable hosts: 62
```

The results from the program match the subnet information calculated by `ipcalc`.

---

## Task 6 — Run All Test Networks with a Shell Loop

Read the input file:

```sh
while read ip prefix; do
    echo "$ip/$prefix"
done < ../tests.txt
```

Run the program for every line:

```sh
while read ip prefix; do
    echo "===== $ip/$prefix ====="
    python3 ipcalc2.py "$ip" "$prefix"
done < ../tests.txt
```

Save the output:

```sh
while read ip prefix; do
    echo "===== $ip/$prefix ====="
    python3 ipcalc2.py "$ip" "$prefix"
done < ../tests.txt | tee results.txt
```

Read it:

```sh
cat results.txt
```

Count the lines:

```sh
wc -l results.txt
```

Number of lines in `results.txt`:

```text
56
```

Show only calculated network addresses:

```sh
grep '^Network:' results.txt
```

Result:

```text
Network: 192.168.1.0
Network: 192.168.1.32
Network: 10.0.16.0
Network: 172.16.4.128
Network: 212.34.250.0
Network: 203.0.113.16
Network: 128.0.0.0
```

---

## Challenge — Same Network or Router?

My machine:

```text
192.168.10.17/27
```

The `/27` mask is:

```text
255.255.255.224
```

The machine belongs to:

```text
192.168.10.0/27
```

Answers:

```text
192.168.10.29: same network / router needed: same network
192.168.10.35: same network / router needed: router needed
8.8.8.8:       same network / router needed: router needed
```

For `192.168.10.29`:

```text
192.168.10.17 AND mask = 192.168.10.0
192.168.10.29 AND mask = 192.168.10.0
```

The networks are equal, so they are on the same subnet.

For `192.168.10.35`:

```text
192.168.10.35 AND mask = 192.168.10.32
```

This is a different subnet, so a router is needed.

For `8.8.8.8`:

```text
8.8.8.8 AND mask = 8.8.8.0
```

This is also a different subnet, so a router is needed.

The test is:

```text
(my_ip AND mask) == (destination_ip AND mask)
```

If the network addresses are equal, the destination is on the same subnet. Otherwise, the packet has to be sent toward a router.

---

## Git Submission

Final files:

- `python/ipcalc2.py`
- `python/results.txt`
- `README.md`

Check:

```sh
git status
```

Add:

```sh
git add ipcalc2.py results.txt ../README.md
```

Commit:

```sh
git commit -m "Complete IPv4 subnet calculator"
```

Check commit:

```sh
git show --stat
```

Final test:

```sh
make test
```

Push:

```sh
git push
```
