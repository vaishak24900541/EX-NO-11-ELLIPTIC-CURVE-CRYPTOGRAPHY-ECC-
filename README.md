# EX-NO-11-ELLIPTIC-CURVE-CRYPTOGRAPHY-ECC

## Aim:
To Implement ELLIPTIC CURVE CRYPTOGRAPHY(ECC)


## ALGORITHM:

1. Elliptic Curve Cryptography (ECC) is a public-key cryptography technique based on the algebraic structure of elliptic curves over finite fields.

2. Initialization:
   - Select an elliptic curve equation \( y^2 = x^3 + ax + b \) with parameters \( a \) and \( b \), along with a large prime \( p \) (defining the finite field).
   - Choose a base point \( G \) on the curve, which will be used for generating public keys.

3. Key Generation:
   - Each party selects a private key \( d \) (a random integer).
   - Calculate the public key as \( Q = d \times G \) (using elliptic curve point multiplication).

4. Encryption and Decryption:
   - Encryption: The sender uses the recipient’s public key and the base point \( G \) to encode the message.
   - Decryption: The recipient uses their private key to decode the message and retrieve the original plaintext.

5. Security: ECC’s security relies on the Elliptic Curve Discrete Logarithm Problem (ECDLP), making it highly secure with shorter key lengths compared to traditional methods like RSA.

## Program:
```

#include <stdio.h>

#define P 17
#define A 2
#define B 2

typedef struct {
    int x, y;
    int infinity;
} Point;

// Modular arithmetic
int mod(int n)
{
    return (n % P + P) % P;
}

// Modular inverse
int inverse(int n)
{
    for (int i = 1; i < P; i++)
        if (mod(n * i) == 1)
            return i;
    return -1;
}

// Point addition
Point add(Point p1, Point p2)
{
    Point r;
    int slope;

    if (p1.infinity) return p2;
    if (p2.infinity) return p1;

    if (p1.x == p2.x && mod(p1.y + p2.y) == 0) {
        r.infinity = 1;
        return r;
    }

    if (p1.x == p2.x && p1.y == p2.y) {
        slope = mod((3 * p1.x * p1.x + A) *
                    inverse(2 * p1.y));
    } else {
        slope = mod((p2.y - p1.y) *
                    inverse(p2.x - p1.x));
    }

    r.x = mod(slope * slope - p1.x - p2.x);
    r.y = mod(slope * (p1.x - r.x) - p1.y);
    r.infinity = 0;

    return r;
}

// Point multiplication
Point multiply(int k, Point g)
{
    Point result = {0, 0, 1};

    while (k > 0) {
        if (k % 2 == 1)
            result = add(result, g);

        g = add(g, g);
        k /= 2;
    }

    return result;
}

int main()
{
    Point G = {5, 1, 0};
    Point publicKey;
    int privateKey;

    printf("Elliptic Curve Cryptography\n");
    printf("Curve: y^2 = x^3 + 2x + 2 mod 17\n");

    printf("Enter private key: ");
    scanf("%d", &privateKey);

    publicKey = multiply(privateKey, G);

    printf("\nBase Point G = (%d, %d)", G.x, G.y);

    if (publicKey.infinity)
        printf("\nPublic Key Q = Point at Infinity");
    else
        printf("\nPublic Key Q = (%d, %d)",
               publicKey.x, publicKey.y);

    printf("\n\nECC Key Generation Successful!\n");

    return 0;
}
```
## Output:

<img width="1418" height="812" alt="image" src="https://github.com/user-attachments/assets/4ccbc7c2-5e3d-4b6a-9f90-da6aeac57512" />

## Result:
The program is executed successfully
