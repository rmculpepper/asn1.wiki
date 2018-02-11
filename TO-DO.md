# TO DO

- add `ANY*` asn1-type, like
  ```
  (define ANY*
    (DELAY
     (CHOICE [boolean BOOLEAN]
             [integer INTEGER]
             [bits BIT-STRING]
             [octets OCTET-STRING]
             [null NULL]
             [oid OBJECT-IDENTIFIER]
             [reloid RELATIVE-OID]
             [enum ENUMERATED]
             [printable-string PrintableString]
             [ia5string IA5String]
             [utf8 UTF8String]
             [sequence (SEQUENCE-OF ANY*)]
           [set (SET-OF ANY*)])))
   ```
