# cryptopals-solves

My solutions for [cryptopals](https://cryptopals.com/) challenges.

Each directory `sets/<set number>/<challenge number>` contains an executable to solve the challenge, possibly along with a `README.md` explaining the key insights of my solution.

## Challenge index

Set 1

1. [My Codebase Setup + Convert hex to base64](sets/1/1)
2. [Fixed XOR](sets/1/2)
3. [Single-byte XOR cipher](sets/1/3)
4. [Detect single-character XOR](sets/1/4)
5. [Implement repeating-key XOR](sets/1/5)
6. [Break repeating-key XOR](sets/1/6)
7. [AES in ECB mode](sets/1/7)
8. [Detect AES in ECB mode](sets/1/8)

Set 2

9. [Implement PKCS#7 padding](sets/2/9)
10. [Implement CBC mode](sets/2/10)
11. [An ECB/CBC detection oracle](sets/2/11)
12. [Byte-at-a-time ECB decryption (Simple)](sets/2/12)
13. [ECB cut-and-paste](sets/2/13)
14. [Byte-at-a-time ECB decryption (Harder)](sets/2/14)
15. [PKCS#7 padding validation](sets/2/15)
16. [CBC bitflipping attacks](sets/2/16)

Set 3

17. [The CBC padding oracle](sets/3/17)
18. [Implement CTR, the stream cipher mode](sets/3/18)
19. [Break fixed-nonce CTR mode using substitutions](sets/3/19)
20. [Break fixed-nonce CTR statistically](sets/3/20)
21. [Implement the MT19937 Mersenne Twister RNG](sets/3/21)
22. [Crack an MT19937 seed](sets/3/22)
23. [Clone an MT19937 RNG from its output](sets/3/23)
24. [Create the MT19937 stream cipher and break it](sets/3/24)

Set 4

25. [Break "random access read/write" AES CTR](sets/4/25)
26. [CTR bitflipping](sets/4/26)
27. [Recover the key from CBC with IV=Key](sets/4/27)
28. [Implement a SHA-1 keyed MAC](sets/4/28)
29. [Break a SHA-1 keyed MAC using length extension](sets/4/29)
30. [Break an MD4 keyed MAC using length extension](sets/4/30)
31. [Implement and break HMAC-SHA1 with an artificial timing leak](sets/4/31)
32. [Break HMAC-SHA1 with a slightly less artificial timing leak](sets/4/32)

Set 5

33. [Implement Diffie-Hellman](sets/5/33)
34. [Implement a MITM key-fixing attack on Diffie-Hellman with parameter injection](sets/5/34)
35. [Implement DH with negotiated groups, and break with malicious "g" parameters](sets/5/35)
