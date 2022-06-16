# Всем привет!

#### Я не знаю что такое документация.

### Содержание вики:
- [Лабы](https://github.com/D35YNC/MyCryptoLabs/wiki/%D0%9B%D0%B0%D0%B1%D1%8B#%D0%9B%D0%B0%D0%B1%D1%8B-%D0%BB%D0%B0%D0%B1%D1%8B-%D0%BB%D0%B0%D0%B1%D1%8B%D0%B1%D1%8B%D0%B1%D1%8B)
  - [Лирическое отступление](https://github.com/D35YNC/MyCryptoLabs/wiki/%D0%9B%D0%B0%D0%B1%D1%8B#%D0%9B%D0%B8%D1%80%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%BE%D0%B5-%D0%BE%D1%82%D1%81%D1%82%D1%83%D0%BF%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5)
- Библиотека
  - Лирическое отступление 2
  - Установка
  - Описание примитивов, классов и прочего мусора


### Структура библиотеки:
(кликабельно кста)
```bash
├── encoding
│   ├── base32.h
│   ├── base64.h
│   ├── cades.cpp
│   ├── cades.h
│   ├── pkcs12.cpp
│   ├── pkcs12.h
│   ├── pkcs7.cpp
│   ├── pkcs7.h
│   ├── pkcs8.cpp
│   ├── pkcs8.h
│   └── pkcs_base.h
├── exceptions.h
├── hash
│   ├── hash_base.h
│   ├── hmac.cpp
│   ├── hmac.h
│   ├── sha256.cpp
│   ├── sha256.h
│   ├── sha512.cpp
│   ├── sha512.h
│   ├── streebog.cpp
│   └── streebog.h
├── public_key
│   ├── elgamal.cpp
│   ├── elgamal.h
│   ├── elgamalkey.cpp
│   ├── elgamalkey.h
│   ├── fiatshamir.cpp
│   ├── fiatshamir.h
│   ├── fiatshamirkey.cpp
│   ├── fiatshamirkey.h
│   ├── rsa.cpp
│   ├── rsa.h
│   ├── rsakey.cpp
│   └── rsakey.h
├── symmetric_key
│   └── key.h
└── utils.h
```