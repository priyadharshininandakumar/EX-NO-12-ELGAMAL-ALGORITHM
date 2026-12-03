# EX-NO-12-ELGAMAL-ALGORITHM

## AIM:
To Implement ELGAMAL ALGORITHM

## ALGORITHM:

1. ElGamal Algorithm is a public-key cryptosystem based on the Diffie-Hellman key exchange and relies on the difficulty of solving the discrete logarithm problem.

2. Initialization:
   - Select a large prime \( p \) and a primitive root \( g \) modulo \( p \) (these are public values).
   - The receiver chooses a private key \( x \) (a random integer), and computes the corresponding public key \( y = g^x \mod p \).

3. Key Generation:
   - The public key is \( (p, g, y) \), and the private key is \( x \).

4. Encryption:
   - The sender picks a random integer \( k \), computes \( c_1 = g^k \mod p \), and \( c_2 = m \times y^k \mod p \), where \( m \) is the message.
   - The ciphertext is the pair \( (c_1, c_2) \).

5. Decryption:
   - The receiver computes \( s = c_1^x \mod p \), and then calculates the plaintext message \( m = c_2 \times s^{-1} \mod p \), where \( s^{-1} \) is the modular inverse of \( s \).

6. Security: The security of the ElGamal algorithm relies on the difficulty of solving the discrete logarithm problem in a large prime field, making it secure for encryption.

## Program:
```

#include <stdio.h>

int power(int base, int exp, int mod)
{
    int result = 1;
    while (exp > 0)
    {
        result = (result * base) % mod;
        exp--;
    }
    return result;
}

int modInverse(int a, int p)
{
    int i;
    for (i = 1; i < p; i++)
    {
        if ((a * i) % p == 1)
            return i;
    }
    return -1;
}

int main()
{
    int p, g, x, k, m;
    int y, c1, c2, s, inverse, decrypted;

    printf("Enter prime number p: ");
    scanf("%d", &p);

    printf("Enter primitive root g: ");
    scanf("%d", &g);

    printf("Enter private key x: ");
    scanf("%d", &x);

    printf("Enter message m: ");
    scanf("%d", &m);

    printf("Enter random key k: ");
    scanf("%d", &k);

    y = power(g, x, p);

    printf("\nPublic Key: (%d, %d, %d)", p, g, y);
    printf("\nPrivate Key: %d", x);

    
    c1 = power(g, k, p);
    c2 = (m * power(y, k, p)) % p;

    printf("\n\nEncrypted Ciphertext: (%d, %d)", c1, c2);

    s = power(c1, x, p);
    inverse = modInverse(s, p);

    decrypted = (c2 * inverse) % p;

    printf("\nDecrypted Message: %d\n", decrypted);

    return 0;
}
```

## Output:
<img width="892" height="507" alt="image" src="https://github.com/user-attachments/assets/82540333-6cd6-45ee-9ba9-b6a99e8bc8fa" />


## Result:
The program is executed successfully.
