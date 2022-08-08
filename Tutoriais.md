## Tutoriais

### Sumário
- [Preparação do Ambiente de Trabalho](##Preparação-do-Ambiente-de-Trabalho)
- [Hello World](###Hello-World)
- [Exemplo de Persistência](###Exemplo-de-Persistência)                       
- [Exemplo de comunicação com servidor](###Comunicação-com-Servidor) 
- [Usando o Google Maps no Flutter](###Usando-o-Google-Maps-no-Flutter)                                     
                                              

## Preparação do Ambiente de Trabalho

- Para utilizar o Flutter, basta seguir as [Instruções de Instalação](https://docs.flutter.dev/get-started/install) da página oficial
> :construction: Projeto em construção :construction:

### Hello World
### Spring Boot
#### Iniciando com Spring Initializr

1. Navegue até https://start.spring.io .
2. Escolha Maven Project.
3. Java
4. Spring Boot 2.7.2
5. Packaging Jar
6. Java 11
7. Clique em Dependências e selecione:    Spring Web, Spring Data JPA e H2 Database
8. Clique em Gerar .
9. Baixe o arquivo ZIP resultante.

#### Crie um aplicativo Web simples

Para criar um controlador web para um aplicativo web simples, como `src/main/java/com/example/springboot/HelloController.java`:

```java
package com.example.springboot;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

	@GetMapping("/")
	public String index() {
		return "Greetings from Spring Boot!";
	}

}
```
A classe é sinalizada como `@RestController`, o que significa que está pronta para uso pelo Spring MVC para lidar com solicitações da web. `@GetMapping` mapas `/` para o método `index()`. Quando invocado de um navegador ou usando curl na linha de comando, o método retorna texto puro. Isso porque `@RestController` combina` @Controller` e `@ResponseBody`, duas anotações que resultam em solicitações da Web retornando dados em vez de uma view.
- [Iniciando Projeto com Spring Boot](https://drive.google.com/file/d/14wXRcJWbWAYbnBBxxM7Fb-VMc0tQmyG2/view?usp=sharing)
### Flutter
#### Criando um aplicativo com Flutter
Com o Flutter já instalado na sua máquina, basta abrir o terminal Windows e navegar até a pasta desejada para inicializar seu projeto e executar o comando abaixo: 
 ```
flutter create primeiro_app
```
O Flutter ficará encarregado de criar todos os arquivos da aplicação. Ainda no terminal navege até o diretório em que foi criado: 
```
cd primeiro_app
```
Para abrir o Visual Studio Code digite:
```
code .
```
#### Executando o aplicativo Flutter em um Emulador Android

Com o emulador já instalado e configurado, abra o arquivo `lib/main.dart`, no Visual Studio Code. Toda a aplicação será iniciada através da função `main` no início do arquivo.
No terminal digite: 
```
flutter run
```
O processo deve demorar alguns minutos e pode ser acompanhado através do terminal.
Ao final do processo o emulador será aberto automaticamente.
- [Iniciando Projeto com Flutter](https://drive.google.com/file/d/1wlIFgdtGDW_jpWUayKO964MX5ezWMn89/view?usp=sharing)
### Exemplo de Persistência
### Comunicação com Servidor
### Usando o Google Maps no Flutter

Para usar o Google Maps no Flutter usamos a biblioteca [Google Maps Flutter](https://pub.dev/packages/google_maps_flutter/install). Vale ressaltar que na documentação do pacote já temos os passos a serem feitos.

O primeiro passo é criar criar sua conta no [Google Cloud](https://console.cloud.google.com/welcome?project=concise-display-358613), adicionar a biblioteca *Maps SDK for Android* e em **credenciais** criar uma chave.


O próximo passo é criar um projeto em flutter com o comando `flutter create nome_do_projeto`, entrar e instalar o pacote. Para instalar o pacote, deve ir no arquivo `pubspec.yaml` e adicionar a seguinte dependência:

```
dependencies:
  google_maps_flutter: ^2.1.10
```

Em seguida, entrar no arquivo `android/app/build.gradle` e setar o `minSdkVersion` como `20`, da seguinte maneira:

```
android {
    defaultConfig {
        minSdkVersion 20
    }
}
```

Então, você deve especificar sua chave API para o usar o Google Maps:

```
<manifest ...
  <application ...
    <meta-data android:name="com.google.android.geo.API_KEY"
               android:value="YOUR KEY HERE"/>
```

Por fim, basta editar seu projeto do seguinte modo:

Arquivo principal (`main.dart`):

```
import 'package:flutter/material.dart';
import 'package:teste_maps/mapspage.dart';

void main() {
  runApp(const MyApp());
  //AIzaSyCunb9vsMF68QSy8-Lxatsu-hb7EDrxZO4
}

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Google Maps',
      theme: ThemeData(
        primarySwatch: Colors.blue,
      ),
      home: const MapsPage(),
    );
  }
}

```

Página do Maps (`mapspage.dart`):
```
import 'package:flutter/material.dart';
import 'package:google_maps_flutter/google_maps_flutter.dart';

class MapsPage extends StatefulWidget {
  const MapsPage({Key? key}) : super(key: key);

  @override
  State<MapsPage> createState() => _MapsPageState();
}

class _MapsPageState extends State<MapsPage> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Maps'),
      ),
      body: const GoogleMap(
        initialCameraPosition: CameraPosition(
          // [-5.05610622268097,-42.79059631958071]
          target: LatLng(-5.05610622268097, -42.79059631958071),
          zoom: 17,
        ),
      ),
    );
  }
}

```

Caso queira, também pode assistir ao vídeo [Usando o Google Maps no Flutter](https://youtu.be/VXHfbj97n94).