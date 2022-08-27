Собственно дока, с описанием всех классов и большинства их public методов

## Encoding

`MyCryptoLib::Base64`  
`static std::string b64Encode(const std::vector<uint8_t> &data);`  
`static std::vector<uint8_t> b64Decode(const std::string &data);`  
Кодирование в- и декодирование из- Base64 соответственно.  
Для `MyCryptoLib::Base32` - методы аналогичны, но с префиксом `b32` вместо `b64`. Методы статические, поэтому создания объекта класса не требуют  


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

`MyCryptoLib::SHA256/512`  
Реализует хэш-функции SHA256 и SHA512 согласно FIPS 180-4  

`MyCryptoLib::Streebog`  
Реализует хэш-функцию "Стрибог" согласно ГОСТ Р34.11-2012  
Из-за особенностей вычисления 256-битного дайджеста у Стрибога предусмотрен метод установки размера дайджеста вручную - `void setMode(int digestSize);`  


`MyCryptoLib::HMAC`  
Инициализация HMAC с хэш-функцией - `HMAC(IHash *hashAlgorythm);`  
Создание дайджеста HMAC - `void create(const std::vector<uint8_t>&, const Key&);`  
Вывод в качестве шеснадцатеричной строки - `std::string hex();`


## Public Key

`MyCryptoLib::RSA`
InPrOgReSs  

`MyCryptoLib::RSAKey`  
InPrOgReSs  

`MyCryptoLib::ElGamal`  
InPrOgReSs  

`MyCryptoLib::ElGamalKey`  
InPrOgReSs  

## Symmetric Key

`MyCryptoLib::Key`  
По факту это обертка над вектором байт :trollface:  
InPrOgReSs  
