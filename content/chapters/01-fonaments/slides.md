# Fonaments

---

## Índex

1. Llenguatges compilats i interpretats
2. El cas de Java
3. Instal·lació de NetBeans i JDK
4. Tipus d'errors

---

## Del codi font al codi màquina

- L'ordinador només executa **codi màquina** (zeros i uns)
- Nosaltres escrivim **codi font** en un llenguatge d'alt nivell
- Cal traduir-lo. Hi ha dues estratègies:
  - **Compilar**: traduir tot el programa abans d'executar-lo
  - **Interpretar**: traduir i executar instrucció a instrucció

---

## Llenguatges compilats

```mermaid
flowchart LR
  F[Codi font] --> C[Compilador] --> X[Executable<br>codi màquina] --> SO[Sistema operatiu]
```

- El **compilador** tradueix tot el programa a codi màquina **una vegada**
- El resultat és un executable que s'executa directament
- ✅ Execució ràpida. Molts errors es detecten abans d'executar
- ❌ L'executable només funciona a un sistema i processador concrets (Windows x86_64, macOS arm64...)
- Exemples: **C**, **C++**, **Rust**, **Go**

---

## Llenguatges interpretats

```mermaid
flowchart LR
  F[Codi font] --> I[Intèrpret] --> R[Execució]
```

- L'**intèrpret** llegeix el codi font i l'executa instrucció a instrucció, cada vegada
- No es genera cap executable
- ✅ El mateix codi funciona a qualsevol sistema que tengui l'intèrpret
- ❌ Execució més lenta. Molts errors no es veuen fins que s'executa aquella línia
- Exemples: **Python**, **JavaScript**, **Ruby**

---

## El cas de Java: compilat i interpretat

```mermaid
flowchart LR
  F[Hola.java<br>codi font] --> C[javac<br>compilador] --> B[Hola.class<br>bytecode]
  B --> JVM[java<br>Java Virtual Machine] --> R[Execució]
```

- El compilador `javac` **no** genera codi màquina, sinó **bytecode**: un codi intermedi neutral (fitxers `.class`)
- La **Java Virtual Machine (JVM)** interpreta el bytecode a cada màquina
  - I compila al vol (JIT) les parts que més s'executen, per anar més ràpid
- El mateix `.class` funciona a Windows, macOS i Linux

> 💡 _"Write once, run anywhere"_

---v

## Comparativa

| | Compilat | Interpretat | Java |
| --- | --- | --- | --- |
| Traducció | Tot, abans d'executar | Instrucció a instrucció | Compilat a bytecode + JVM |
| Resultat | Executable | Cap | Fitxers `.class` |
| Portabilitat | Un sistema concret | Allà on hi hagi intèrpret | Allà on hi hagi JVM |
| Velocitat | Alta | Més baixa | Alta (gràcies al JIT) |
| Exemples | C, C++, Rust, Go | Python, JavaScript | Java, Kotlin |

---v

## Hola món

```java
public class Hola {
    public static void main(String[] args) {
        System.out.println("Hola món!");
    }
}
```

Des d'un terminal:

```sh
javac Hola.java   # compila: genera Hola.class
java Hola         # la JVM executa el bytecode
```

> 💡 A classe ho farem tot des de **NetBeans**, que fa aquests passos per nosaltres

---v

## JDK, JRE i JVM

- **JVM** (_Java Virtual Machine_): executa el bytecode
- **JRE** (_Java Runtime Environment_): JVM + biblioteques. Basta per **executar** programes Java
- **JDK** (_Java Development Kit_): JRE + compilador (`javac`) i eines. Necessari per **programar** en Java

> ⚠️ Per programar necessitam el **JDK**, no només el JRE

---

## Instal·lació de NetBeans i JDK

- **NetBeans**: l'entorn de desenvolupament (IDE) que farem servir
- Hi ha instal·ladors **tot en un** (NetBeans + JDK) a [installers.friendsofapachenetbeans.org](https://installers.friendsofapachenetbeans.org/)
- L'instal·lador que heu de fer servir depèn del vostre **sistema operatiu** i del vostre **processador**

---v

## Windows

Només hi ha versió per a x86_64:

- [Windows (x86_64)](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/releases/download/nb31/Apache-NetBeans-31.exe)

---v

## macOS

Heu de saber si el processador és **Intel** o **Apple M**:

- Icona d'Apple (a dalt a l'esquerra) → **About This Mac**
  - _"Processor: 2.8 GHz Quad-Core Intel Core i7"_ → **x86_64**
  - _"Chip: Apple M1 Pro"_ → **arm64**

Instal·ladors:

- [macOS (x86_64)](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/releases/download/nb31/Apache-NetBeans-31-x86_64.pkg)
- [macOS (arm64)](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/releases/download/nb31/Apache-NetBeans-31-arm64.pkg)

---v

## Linux

Hi ha la distinció entre x86 i ARM, i paquets distints segons la distribució:

- [Basada en Debian, processador x86 (.deb x86_64)](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/releases/download/nb31/apache-netbeans_31-1_amd64.deb)
- [Basada en RHEL, processador x86 (.rpm x86_64)](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/releases/download/nb31/Apache-NetBeans-31-0.x86_64.rpm)
- [Basada en Debian, processador ARM (.deb arm64)](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/releases/download/nb31/apache-netbeans_31-1_arm64.deb)

> 💡 No sabeu quin processador teniu? Executau `uname -m` en un terminal

---

## Tipus d'errors

| Tipus | Causa | Efecte |
| --- | --- | --- |
| **Compilació** | No escriure el codi com toca (lèxic, sintaxi, semàntica) | El codi no compila. NetBeans el subratlla en vermell |
| **Execució** | Acció no permesa durant l'execució (dividir per 0, accedir a un element inexistent...) | El programa s'interromp i deixa de funcionar |
| **Lògics** | Algorisme mal pensat o mal traduït a codi (sumar en comptes de restar...) | El programa funciona, però no fa el que toca |

---v

## Tipus d'errors

![Codi compilat correctament... error d'execució](./img/runtime-error.jpg)

> ⚠️ Encara que el programa compili, pot fallar o no fer el que toca

---

## Resum

- Els ordinadors només executen **codi màquina**
- **Compilats**: es tradueixen una vegada a un executable (C, Rust...)
- **Interpretats**: un intèrpret executa el codi font directament (Python...)
- **Java**: `javac` compila a **bytecode** (`.class`) i la **JVM** l'executa a qualsevol sistema
- Per programar necessitam el **JDK**. Farem servir **NetBeans**
- Errors de **compilació**, d'**execució** i **lògics**
