# Собственно док


## Encoding

`MyCryptoLib::Base64`
Кодирование:  
 - `static std::string b64Encode(const std::vector<uint8_t> &data);`
 - [Дописать перегрузку]
Декодирование:  
 - `static std::vector<uint8_t> b64Decode(const std::string &data);`
Для `MyCryptoLib::Base32` - методы аналогичны, но с префиксом `b32` вместо `b64`.  


`MyCryptoLib::PKCSBase`
Базовый класс для PKCS_X
 - Обеспечивает доступ к данным, которые хранятся внутри "PKCS-структуры", извне по индексу:
`std::vector<uint8_t> getField(int __index) const`
// ps индекс ВоЗмОжНо будет заменен OID'ом
// пока не осилил нормальный ASN.1 и тп фигню =)
 - Обеспечивает конвертацию объекта в байты
`std::vector<uint8_t> toBytes() const`
 - Обеспечивает конвертацию объекта в PEM структуру
`std::vector<uint8_t> toPem() const`
// От настоящего PEM тут только название, заголовки "-----BEGIN PRIVATE...", и B64Encode-данные внутри =)

`MyCryptoLib::PKCS7`
`MyCryptoLib::PKCS8/12`
`MyCryptoLib::CAdES`

## Hash

`MyCryptoLib::HashBase`
Базовый класс для всех хэш-функций

#### `MyCryptoLib::SHA256/512`
BASED ON `HashBase` Abstract Class  
Вычисление дайджеста:  
 - `void update(const std::vector<uint8_t>&) override;` + 2 overloads - Update digest
 - `OvErLoAd`

Вывод:  
 - `std::string hexDigest();` (from IHash) - gets digest
 - `mOr3`

#### `MyCryptoLib::Streebog`
BASED ON `IHash` Abstract Class  
`void setMode(int digestSize);` - Устанавливает размер дайджеста  
Остальное аналогично SHA(т.е согласно интерфейсу)  

#### `MyCryptoLib::HMAC`
Конструктор:  
 - `HMAC(IHash *hashAlgorythm);` - HMAC init

Вычисление HMAC:
 - `void create(const std::vector<uint8_t>&, const Key&);` + 1 overload - create HMAC

Вывод:  
 - `std::string hex();` - HMAC output

## Public Key

#### `MyCryptoLib::RSA`
InPrOgReSs  

#### `MyCryptoLib::ElGamal`
InPrOgReSs  

#### `MyCryptoLib::RSAKey`
InPrOgReSs  

#### `MyCryptoLib::ElGamalKey`
InPrOgReSs  

## Symmetric Key

#### `MyCryptoLib::Key`
По факту это обертка над вектором байт :trollface:  
InPrOgReSs  
