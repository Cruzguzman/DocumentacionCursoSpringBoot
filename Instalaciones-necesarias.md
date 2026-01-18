# Guía Completa de Instalación para Java y Spring Boot
## Windows, macOS y Linux

---

## 📋 Requisitos Previos

Antes de comenzar, necesitarás instalar las siguientes herramientas en orden:

1. **Java Development Kit (JDK)** - versión 17 o superior
2. **IntelliJ IDEA Community Edition** - IDE gratuito
3. **Maven o Gradle** - gestores de dependencias (Maven viene incluido con IntelliJ)
4. **Git** - control de versiones (opcional pero recomendado)
5. **Postman** - para probar APIs (opcional)

---

## ☕ 1. Instalación de Java JDK

Spring Boot 3.x requiere **Java 17 o superior**. Recomendamos Java 17 LTS o Java 21 LTS.

### Windows

#### Opción A: Descargar desde Oracle o Adoptium

1. Visita [https://adoptium.net/](https://adoptium.net/)
2. Descarga **Eclipse Temurin 17 (LTS)** o **21 (LTS)** para Windows
3. Ejecuta el instalador `.msi`
4. Durante la instalación, marca las opciones:
   - ✅ Set JAVA_HOME variable
   - ✅ Add to PATH
   - ✅ JavaSoft registry keys

#### Opción B: Usando Chocolatey (si tienes Chocolatey instalado)

```powershell
choco install temurin17
```

#### Verificar instalación en Windows

Abre **PowerShell** o **CMD** y ejecuta:

```bash
java -version
javac -version
echo %JAVA_HOME%
```

Deberías ver algo como:
```
openjdk version "17.0.9" 2023-10-17
OpenJDK Runtime Environment Temurin-17.0.9+9 (build 17.0.9+9)
```

#### Configurar JAVA_HOME manualmente (si es necesario)

1. Abre **Panel de Control** → **Sistema** → **Configuración avanzada del sistema**
2. Clic en **Variables de entorno**
3. En **Variables del sistema**, clic en **Nueva**
4. Nombre: `JAVA_HOME`
5. Valor: ruta de instalación (ej: `C:\Program Files\Eclipse Adoptium\jdk-17.0.9.9-hotspot`)
6. Edita la variable **Path** y agrega: `%JAVA_HOME%\bin`

---

### macOS

#### Opción A: Usando Homebrew (Recomendado)

```bash
# Instalar Homebrew si no lo tienes
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Instalar Java 17
brew install openjdk@17

# Crear symlink para que el sistema reconozca Java
sudo ln -sfn $(brew --prefix)/opt/openjdk@17/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-17.jdk
```

#### Opción B: Descargar desde Adoptium

1. Visita [https://adoptium.net/](https://adoptium.net/)
2. Descarga **Eclipse Temurin 17** para macOS (archivo `.pkg`)
3. Ejecuta el instalador

#### Configurar JAVA_HOME en macOS

Edita tu archivo de configuración de shell:

Para **Zsh** (default en macOS Catalina+):
```bash
nano ~/.zshrc
```

Para **Bash**:
```bash
nano ~/.bash_profile
```

Agrega al final:
```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
export PATH=$JAVA_HOME/bin:$PATH
```

Guarda (Ctrl+O, Enter, Ctrl+X) y recarga:
```bash
source ~/.zshrc  # o source ~/.bash_profile
```

#### Verificar instalación en macOS

```bash
java -version
javac -version
echo $JAVA_HOME
```

---

### Linux (Ubuntu/Debian)

#### Usando apt

```bash
# Actualizar repositorios
sudo apt update

# Instalar Java 17
sudo apt install openjdk-17-jdk -y

# Verificar instalación
java -version
javac -version
```

#### Configurar JAVA_HOME en Linux

```bash
# Editar .bashrc o .zshrc
nano ~/.bashrc

# Agregar al final
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH

# Recargar configuración
source ~/.bashrc
```

Para encontrar la ruta exacta de Java:
```bash
sudo update-alternatives --config java
```

---

### Linux (Fedora/RHEL/CentOS)

```bash
# Instalar Java 17
sudo dnf install java-17-openjdk-devel -y

# Verificar
java -version
```

---

## 🧠 2. Instalación de IntelliJ IDEA Community

### Windows

1. Visita [https://www.jetbrains.com/idea/download/#section=windows](https://www.jetbrains.com/idea/download/#section=windows)
2. Descarga **IntelliJ IDEA Community Edition** (versión gratuita)
3. Ejecuta el instalador `.exe`
4. Durante la instalación, selecciona:
   - ✅ Create Desktop Shortcut
   - ✅ Update PATH variable
   - ✅ Add "Open Folder as Project"
   - ✅ .java - Associate with IntelliJ IDEA
5. Completa la instalación y reinicia si es necesario

### macOS

#### Opción A: Descargar desde JetBrains

1. Visita [https://www.jetbrains.com/idea/download/#section=mac](https://www.jetbrains.com/idea/download/#section=mac)
2. Descarga **IntelliJ IDEA Community Edition**
3. Abre el archivo `.dmg`
4. Arrastra el ícono de IntelliJ IDEA a la carpeta **Applications**

#### Opción B: Usando Homebrew

```bash
brew install --cask intellij-idea-ce
```

### Linux (Ubuntu/Debian)

#### Opción A: Usando Snap (Recomendado)

```bash
sudo snap install intellij-idea-community --classic
```

#### Opción B: Descargar desde JetBrains

1. Visita [https://www.jetbrains.com/idea/download/#section=linux](https://www.jetbrains.com/idea/download/#section=linux)
2. Descarga el archivo `.tar.gz`
3. Extrae y ejecuta:

```bash
cd ~/Downloads
tar -xzf ideaIC-*.tar.gz
cd idea-IC-*/bin
./idea.sh
```

### Linux (Fedora/RHEL)

```bash
# Usando Flatpak
flatpak install flathub com.jetbrains.IntelliJ-IDEA-Community

# O usando snap
sudo snap install intellij-idea-community --classic
```

---

## 📦 3. Instalación de Maven (Opcional)

Maven viene **incluido con IntelliJ IDEA**, pero si deseas usarlo desde la línea de comandos:

### Windows

#### Opción A: Usando Chocolatey

```powershell
choco install maven
```

#### Opción B: Manual

1. Descarga desde [https://maven.apache.org/download.cgi](https://maven.apache.org/download.cgi)
2. Extrae el archivo `.zip` en `C:\Program Files\Apache\maven`
3. Configura variables de entorno:
   - `MAVEN_HOME`: `C:\Program Files\Apache\maven\apache-maven-3.x.x`
   - Agrega a `Path`: `%MAVEN_HOME%\bin`

### macOS

```bash
brew install maven
```

### Linux

```bash
# Ubuntu/Debian
sudo apt install maven -y

# Fedora/RHEL
sudo dnf install maven -y
```

### Verificar instalación

```bash
mvn -version
```

---

## 🐙 4. Instalación de Git (Opcional pero recomendado)

### Windows

1. Descarga desde [https://git-scm.com/download/win](https://git-scm.com/download/win)
2. Ejecuta el instalador
3. Usa las opciones por defecto
4. Durante la instalación:
   - Editor: selecciona tu preferido (o deja Vim)
   - PATH: "Git from the command line and also from 3rd-party software"
   - Line ending: "Checkout Windows-style, commit Unix-style"

```bash
# Verificar
git --version
```

### macOS

```bash
# Git viene preinstalado, pero puedes actualizarlo
brew install git
```

### Linux

```bash
# Ubuntu/Debian
sudo apt install git -y

# Fedora/RHEL
sudo dnf install git -y
```

### Configurar Git (Todas las plataformas)

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"
```

---

## 📮 5. Instalación de Postman (Opcional)

Para probar APIs REST que crearás con Spring Boot.

### Todas las plataformas

1. Visita [https://www.postman.com/downloads/](https://www.postman.com/downloads/)
2. Descarga la versión para tu sistema operativo
3. Instala normalmente

### Alternativas ligeras

**Desde la terminal:**
```bash
# curl (ya viene en macOS/Linux)
curl -X GET http://localhost:8080/api/users

# httpie (más amigable)
# macOS
brew install httpie

# Linux
sudo apt install httpie

# Uso
http GET http://localhost:8080/api/users
```

---

## 🚀 6. Crear tu Primer Proyecto Spring Boot

### Método 1: Usando Spring Initializr (Web)

1. Ve a [https://start.spring.io/](https://start.spring.io/)
2. Configura tu proyecto:
   - **Project**: Maven
   - **Language**: Java
   - **Spring Boot**: 3.2.x (última versión estable)
   - **Project Metadata**:
     - Group: `com.example`
     - Artifact: `demo`
     - Name: `demo`
     - Package name: `com.example.demo`
     - Packaging: **Jar**
     - Java: **17** o **21**
   - **Dependencies** (agrega estas para empezar):
     - Spring Web
     - Spring Boot DevTools
     - Spring Data JPA (si usarás base de datos)
     - H2 Database (base de datos en memoria para practicar)
     - Lombok (opcional, pero útil)

3. Clic en **Generate** (Ctrl+Enter)
4. Se descargará un archivo `.zip`

### Método 2: Desde IntelliJ IDEA (Recomendado)

1. Abre IntelliJ IDEA
2. Clic en **New Project**
3. Selecciona **Spring Initializr** en el panel izquierdo
4. Configura:
   - **Server URL**: https://start.spring.io (default)
   - Clic en **Next**
5. Completa los campos:
   - **Name**: demo
   - **Location**: donde quieres guardar el proyecto
   - **Language**: Java
   - **Type**: Maven
   - **Group**: com.example
   - **Artifact**: demo
   - **Package name**: com.example.demo
   - **JDK**: 17 o 21
   - **Java**: 17 o 21
   - **Packaging**: Jar
6. Clic en **Next**
7. Selecciona dependencias:
   - **Developer Tools**:
     - ✅ Spring Boot DevTools
     - ✅ Lombok (opcional)
   - **Web**:
     - ✅ Spring Web
   - **SQL** (si vas a trabajar con bases de datos):
     - ✅ Spring Data JPA
     - ✅ H2 Database
8. Clic en **Create**

IntelliJ descargará todas las dependencias automáticamente (puede tardar unos minutos la primera vez).

---

## ✅ 7. Verificar que Todo Funciona

### Estructura del Proyecto

Tu proyecto debe tener esta estructura:

```
demo/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── demo/
│   │   │               └── DemoApplication.java
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── static/
│   │       └── templates/
│   └── test/
│       └── java/
│           └── com/
│               └── example/
│                   └── demo/
│                       └── DemoApplicationTests.java
├── pom.xml (si usaste Maven)
└── build.gradle (si usaste Gradle)
```

### Crear un Controlador de Prueba

1. En IntelliJ, navega a `src/main/java/com/example/demo`
2. Clic derecho en el paquete → **New** → **Java Class**
3. Nombre: `HelloController`
4. Pega este código:

```java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {
    
    @GetMapping("/")
    public String hello() {
        return "¡Hola! Spring Boot está funcionando correctamente 🚀";
    }
    
    @GetMapping("/api/saludo")
    public String saludo() {
        return "¡Bienvenido al curso de Spring Boot!";
    }
}
```

### Ejecutar la Aplicación

#### Opción 1: Desde IntelliJ

1. Abre el archivo `DemoApplication.java`
2. Verás un ícono de "play" verde al lado de la clase
3. Clic en el ícono → **Run 'DemoApplication'**
4. O usa el atajo: **Shift+F10** (Windows/Linux) o **Ctrl+R** (macOS)

#### Opción 2: Desde la Terminal

```bash
# Navega a la carpeta del proyecto
cd ruta/a/tu/proyecto/demo

# Si usas Maven (wrapper incluido)
./mvnw spring-boot:run        # macOS/Linux
mvnw.cmd spring-boot:run      # Windows

# Si usas Gradle (wrapper incluido)
./gradlew bootRun              # macOS/Linux
gradlew.bat bootRun            # Windows
```

### Probar la Aplicación

1. Espera a que la consola muestre:
   ```
   Tomcat started on port(s): 8080 (http)
   Started DemoApplication in X.XXX seconds
   ```

2. Abre tu navegador web

3. Visita:
   - [http://localhost:8080/](http://localhost:8080/)
   - [http://localhost:8080/api/saludo](http://localhost:8080/api/saludo)

4. Deberías ver los mensajes definidos en el controlador

### Usando Postman o curl

```bash
# Con curl
curl http://localhost:8080/
curl http://localhost:8080/api/saludo

# Con httpie
http GET http://localhost:8080/
```

---

## 🐛 Solución de Problemas Comunes

### Problema: "JAVA_HOME is not set"

**Solución**: Revisa la sección de configuración de JAVA_HOME para tu sistema operativo.

### Problema: "Port 8080 is already in use"

**Solución**: Otro proceso está usando el puerto 8080.

**Opción 1**: Encuentra y mata el proceso:
```bash
# Windows
netstat -ano | findstr :8080
taskkill /PID [número_de_proceso] /F

# macOS/Linux
lsof -i :8080
kill -9 [PID]
```

**Opción 2**: Cambia el puerto en `application.properties`:
```properties
server.port=8081
```

### Problema: IntelliJ no reconoce las clases de Spring

**Solución**: 
1. Clic derecho en el proyecto → **Maven** → **Reload Project**
2. O: **File** → **Invalidate Caches** → **Invalidate and Restart**

### Problema: "Cannot resolve symbol" en las anotaciones de Spring

**Solución**: Las dependencias no se descargaron correctamente.
```bash
# Desde terminal en la carpeta del proyecto
./mvnw clean install
```

O desde IntelliJ: **Maven** (panel derecho) → clic en el ícono de recarga

---

## 📚 Recursos Adicionales

### Documentación Oficial

- Spring Boot: [https://spring.io/projects/spring-boot](https://spring.io/projects/spring-boot)
- Spring Guides: [https://spring.io/guides](https://spring.io/guides)
- IntelliJ IDEA Docs: [https://www.jetbrains.com/help/idea](https://www.jetbrains.com/help/idea)

### Atajos Útiles de IntelliJ

| Acción | Windows/Linux | macOS |
|--------|---------------|-------|
| Ejecutar aplicación | Shift+F10 | Ctrl+R |
| Debug | Shift+F9 | Ctrl+D |
| Buscar clase | Ctrl+N | Cmd+O |
| Buscar archivo | Ctrl+Shift+N | Cmd+Shift+O |
| Autocompletar | Ctrl+Space | Ctrl+Space |
| Formatear código | Ctrl+Alt+L | Cmd+Opt+L |
| Organizar imports | Ctrl+Alt+O | Cmd+Opt+O |
| Refactorizar/Renombrar | Shift+F6 | Shift+F6 |
| Generar código | Alt+Insert | Cmd+N |

---

## ✅ Checklist Final

Antes de comenzar el curso, verifica:

- [ ] Java 17+ instalado y `java -version` funciona
- [ ] `JAVA_HOME` configurado correctamente
- [ ] IntelliJ IDEA Community instalado
- [ ] Maven funcionando (incluido en IntelliJ o instalado aparte)
- [ ] Git instalado y configurado (opcional)
- [ ] Postman instalado (opcional)
- [ ] Proyecto Spring Boot creado
- [ ] Aplicación ejecuta sin errores
- [ ] Puedes acceder a http://localhost:8080/

---

## 🎯 Próximos Pasos

1. Familiarízate con la estructura de un proyecto Spring Boot
2. Explora las anotaciones básicas: `@RestController`, `@GetMapping`, `@PostMapping`, etc.
3. Aprende sobre inyección de dependencias con `@Autowired` y `@Service`
4. Practica con Spring Data JPA para persistencia
5. Implementa validaciones con Bean Validation
6. Configura Swagger/OpenAPI para documentar tu API

**¡Estás listo para comenzar tu curso de Spring Boot!** 🚀