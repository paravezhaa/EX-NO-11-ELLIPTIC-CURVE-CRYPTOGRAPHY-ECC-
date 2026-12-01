# EX-NO-11-ELLIPTIC-CURVE-CRYPTOGRAPHY-ECC

#### Developed by: PARAVEZHAA M
#### Register Number: 212225220070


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
long long int mod_exp(long long int base, long long int exp, long long int mod) { 
    long long int result = 1; 
    while (exp > 0) { 
        // If exp is odd, multiply base with result 
        if (exp % 2 == 1) 
            result = (result * base) % mod; 
 
        // Now exp must be even, so divide by 2 and square the base 
        exp = exp >> 1; // equivalent to exp = exp / 2 
        base = (base * base) % mod; 
    } 
    return result; 
} 
 
int main() { 
    long long int P, G, a, b, x, y, ka, kb; 
 
    printf("Enter the value of P: "); 
    scanf("%lld", &P);  
    printf("The value of P: %lld\n", P); 
 
    printf("Enter the value of G (Primitive root of P): "); 
    scanf("%lld", &G);  
    printf("The value of G: %lld\n\n", G); 
 
    printf("Enter the private key for Alice (a): "); 
    scanf("%lld", &a); 
    x = mod_exp(G, a, P);  
 
 
    printf("Enter the private key for Bob (b): "); 
    scanf("%lld", &b); 
    y = mod_exp(G, b, P); 
 
 
    ka = mod_exp(y, a, P); // Alice computes the shared key ka = y^a % P 
    kb = mod_exp(x, b, P); // Bob computes the shared key kb = x^b % P 
 
printf("\nShared secret key for Alice : %lld\n", ka); 
printf("Shared secret key for Bob : %lld\n", kb); 
return 0; 
}
```
## Output:
<img width="711" height="325" alt="image" src="https://github.com/user-attachments/assets/4fb1d8fc-4eac-45b8-b76b-64e22824363b" />


## Result:
The program is executed successfully

