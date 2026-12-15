---
title: "General - Mathematics"
date: 2026-12-15 08:40:55 +0900
categories: ["CTF/Wargame", "CryptoHack"]
tags: ["cryptohack", "GENERAL", "Mathematics"]
tistory_url: https://heahgo.tistory.com/entry/General-Mathematics
published: true
obsidian_source: "6. Posts/tistory/CTF Wargame - CryptoHack/General - Mathematics.md"
---

문제 링크 : <https://cryptohack.org/challenges/general/>

[CryptoHack – Home](https://cryptohack.org)

## Greatest Common Divisor

a=66528,b=52920가 주어졌고 gcd(a, b) (i. e. a와 b의 최대 공약수) 의 값을 구하는 문제이다.

### 풀이

최대공약수는 유클리드 알고리즘을 통해 구할 수 있다.

유클리드 알고리즘에 대해 더 알아보고 싶다면 아래 블로그 글 참고하기 바란다.

[확장 유클리드 알고리즘 (Extended Euclidean Algorithm)](/posts/확장-유클리드-알고리즘-extended-euclidean-algorithm/)

#### ex.py

```python
a = 66528
b = 52920

def gcd(a, b): # Greatest Common Divisor with Euclidean Algorithm
    while b != 0:
        r = a % b
        a, b = b, r
    return a

print(gcd(a, b))
```

#### 출력(flag)

값이 너무 작아서 안보여줄거다.

## Extended GCD

두 소수 p=26513,q=32321가 주어지며 p⋅u + q⋅v = gcd(p, q)를 만족하는 u, v 중에서 가장 작은 값이 flag이다.

### 풀이

p, q는 서로 다른 소수이므로 gcd(p, q) = 1이므로 식을 다시 쓰면 p⋅u + q⋅v = 1 이므로 u, v의 값을 구하는 문제는 곧,

p^(-1) (mod q), q^(-1) (mod p)를 구하는 문제로 말로 풀어 설명하면 각각의 소수에 대한 모듈려 역원을 구하는 문제이다.

모듈러 역원은 확장 유클리드 알고리즘을 통해 구할 수 있으며, 이에 대한 내용은 아래 블로그를 참고하기 바란다.

[확장 유클리드 알고리즘 (Extended Euclidean Algorithm)](/posts/확장-유클리드-알고리즘-extended-euclidean-algorithm/)

파이썬의 내장 메서드인 pow는 내부적으로 확장 유클리드 알고리즘을 통해 모듈러 역원을 구해준다.

#### ex.py

```python
p = 26513
q = 32321

def extended_euclidean_algorithm(a,b): # a * s + b * t = gcd(a, b)
    r0, r1 = a, b
    s0, s1, t0, t1 = 1, 0, 0, 1

    while(r1):
        q = r0 // r1
        temp = r0 - r1 * q
        r0 = r1
        r1 = temp
        temp = s0 - s1 * q
        s0 = s1
        s1 = temp
        temp = t0 - t1 * q
        t0 = t1
        t1 = temp                       # if gcd(a, b) == 1 then s0 is modular inverse (a mod b)
                                        # r0 is gcd(a, b)
    return (a, s0, b, t0, r0)           # a * s0 + b * t0 = r0

result = extended_euclidean_algorithm(p, q)
u, v = result[1], result[3]

assert u % q == pow(p, -1, q)
assert v % p == pow(q, -1, p)

print(min(u, v))
```

#### 출력(flag)

값이 너무 작아서 안보여줄거다.

## Modular Arithmetic 1

![tistory-1797315672309-1](/assets/img/posts/general-mathematics/tistory-1797315672309-1.png)

위 합동식의 해(x, y)를 구하rh x, y중 가장 작은 양의 정수를 가지는 값이 flag 이다.

### 풀이

파이썬의 나머지 연산인 "%"를 사용하면 간단하게 구할 수 있다.

#### ex.py

```python
x = 11 % 6
y = 8146798528947 % 17

print(min(x, y))
```

#### 출력(flag)

값이 너무 작아서 안보여줄거다.

## Modular Arithmetic 2

소수 p = 65537가 주어지며 273246787654^65536 (mod p) 을 계산한 결과가 flag이다.

파이썬 pow메서드를 통해 pow(273246787654, 65536, 65537)를 쓰면 내부적으로 페르마 소정리를 이용하는건지는 모르겠는데 계산이 빠르다.

#### 페르마 소정리

<details markdown="1">
<summary>더보기</summary>

![tistory-1797315672309-2](/assets/img/posts/general-mathematics/tistory-1797315672309-2.png)

65536 = 65537 - 1 = p -1 이므로 273246787654^65536 (mod p) = 273246787654^(p-1) (mod p) 이다.

따라서 페르마 소정리에 의해 정답은 그거인데 flag이니까 말은 안하겠다.

</details>

#### ex.py

```python
p = 65537
a = 273246787654
b = 65536
print(pow(a, b, p)) # 이거 할 필요도 없이 암산 가능함
```

#### 출력(flag)

값이 너무 작아서 안보여줄거다.

## Modular Inverting

3 ⋅ d ≡ 1 (mod 13)을 만족하는 d를 구하는 문제이다.

### 풀이

3 ⋅ d ≡ 1 (mod 13)에서 d를 모듈러 13에 대한 3의 역원이라고 부른다.

위 식을 변형을 하면 d ≡ 3^(-1) (mod 13) 이므로 3^(-1) (mod 13) 를 구하면 된다.

역원을 구하는 방법은 주어진 식의 값이 충분히 작기 때문에 노가다를 하는 방법이 있기는 한데,

Extended GCD 문제에서 다뤘던 확장 유클리드 알고리즘을 이용하면 구할 수 있다. 그리고 이를 사용하는 파이썬의 pow 메서드를 사용하면 쉽게 구할 수 있다. ( pow 메서드의 2번째 인자에 -1을 넣으면 된다. )

참고로 a ⋅ d ≡ 1 (mod m)인 d(=모듈러13에 대한 a의 역원)가 존재하려면 gcd(a, m) = 1 이어야 역원이 존재한다.

#### ex.py

```python
print(pow(3, -1, 13))
```

#### 출력(flag)

값이 너무 작아서 안보여줄거다.

![tistory-1797315672309-3](/assets/img/posts/general-mathematics/tistory-1797315672309-3.png)
