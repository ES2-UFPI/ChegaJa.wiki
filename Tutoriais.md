[Preparação do Ambiente de Trabalho](##Preparação-do-Ambiente-de-Trabalho)

| [Exemplos](##Exemplos)                                                      |
|-----------------------------------------------------------------------------|
| [Exemplo de Persistência](###Exemplo-de-Persistência)                       |
| [Exemplo que envolva comunicação com servidor](###Comunicação-com-Servidor) |
| [Exemplo avançado](###Exemplo-avançado)                                     |
| [Hellow World](###Hello-World)                                              |

## Preparação do Ambiente de Trabalho

- Para utilizar o Flutter, basta seguir as [Instruções de Instalação](https://docs.flutter.dev/get-started/install) da página oficial
> :construction: Projeto em construção :construction:

## Exemplos
> :construction: Projeto em construção :construction:

### Hello World
#### Spring Boot
- [Iniciando Projeto com Spring Boot](https://drive.google.com/file/d/14wXRcJWbWAYbnBBxxM7Fb-VMc0tQmyG2/view?usp=sharing), por Elúvya
#### Flutter
- [Iniciando Projeto com Flutter](https://drive.google.com/file/d/1wlIFgdtGDW_jpWUayKO964MX5ezWMn89/view?usp=sharing), por Elúvya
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