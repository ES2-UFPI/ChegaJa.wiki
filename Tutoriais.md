## Tutoriais

### Sumário
- [Preparação do Ambiente de Trabalho](##Preparação-do-Ambiente-de-Trabalho)
- [Hello World](###Hello-World)
- [Exemplo de Persistência](###Exemplo-de-Persistência)                       
- [Exemplo de comunicação com servidor](###Comunicação-com-Servidor) 
- [Usando o Google Maps no Flutter](###Usando-o-Google-Maps-no-Flutter)                                     
                                              
## Preparação do Ambiente de Trabalho

- Para utilizar o Flutter, basta seguir as [Instruções de Instalação](https://docs.flutter.dev/get-started/install) da página oficial

---

### Iniciando com Spring Initializr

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

Caso queira, também pode assistir ao vídeo [Iniciando Projeto com Spring Boot](https://drive.google.com/file/d/14wXRcJWbWAYbnBBxxM7Fb-VMc0tQmyG2/view?usp=sharing), por Eluvya Piauilino.

---

### Iniciando com Flutter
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

Caso queira, também pode assistir ao vídeo [Iniciando Projeto com Flutter](https://drive.google.com/file/d/1wlIFgdtGDW_jpWUayKO964MX5ezWMn89/view?usp=sharing), por Eluvya Piauilino.

--- 

### Persistindo dados com o springboot

Primeiramente é necessário ter instalado o java na versão 17, caso não tenha você não tenha pode fazer o download [aqui](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
Também usaremos o postgresql e recomendamos o download do pgadmin [aqui](https://www.pgadmin.org/download/)

Agora, vamos iniciar o nosso projeto no site start.spring.io.
As dependências que serão utilizadas são:Lombook, Spring web, Spring JPA e Postgresql driver.

De posse do projeto, precisamos preencher o app aplication.properties para fazer a conexão com o banco de dados
```
spring.datasource.url= jdbc:postgresql://localhost:5432/chega_ja
spring.datasource.username=postgres
spring.datasource.password=1234
spring.jpa.hibernate.ddl-auto=update
```
Lembrando que estes parêmetros devem ser preenchidos de acordo com a database criada em seu computador.

Agora vamos criar a classe que representará uma tabela em nosso banco de dados:
```
@Data
@AllArgsConstructor
@NoArgsConstructor
@Entity
public class Empresa {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String cnpj;
    private String nome;

    public EmpresaDto toDto(){
        return new EmpresaDto(this.id,this.cnpj,this.nome);
    }
```
A anotação que faz com que essa classe seja reconhecida como algo que gerará uma tabala em nosso banco de dados é o @Entity ele que diz que essa classe é uma entidade do banco.

No entanto, não é considerado uma boa prática utilizar classes de entidades como objetos de requisições, então vamos criar duas classes, uma que será responsável por receber os dados vidos de requisições e a outra que enviará os dados da nossa API
```
@Data
@AllArgsConstructor
@NoArgsConstructor
public class EmpresaDto {
    private Long id;
    private String cnpj;
    private String nome;
}
```
```
@Data
@AllArgsConstructor
@NoArgsConstructor
public class EmpresaForm {
    private String cnpj;
    private String nome;

    public Empresa toEntity(){
        Empresa empresa = new Empresa();
        empresa.setCnpj(this.cnpj);
        empresa.setNome(this.nome);
        return empresa;
    }
}
```
Também temos que criar uma interface que será a responsável por persistir os dados de nossa entidade:
```
public interface EmpresaRepository extends JpaRepository<Empresa, Long> {
}
```
Com isso, podemos agora, criar um método para receber um formulário(form) de uma empresa, converter em entidade Empresa, salvá-lo e depois retornar o dto para exibição.
```
@RequiredArgsConstructor
@Service
public class EmpresaService {
    private final EmpresaRepository repository;

    public EmpresaDto cadastrar(EmpresaForm form){
        Empresa empresa = form.toEntity();
        repository.save(empresa);
        return empresa.toDto();
    }
}
```
Agora, vamos criar um endpoint em que possamos chamar esse método. Para mapear esse endpoint, utilizamos a anotação @RequestMapping("/empresa") que faz com que os métodos sejam chamados apartir do path "<raiz>/empresa"
```
@RestController
@RequestMapping("/empresa")
@RequiredArgsConstructor
public class EmpresaController {
    private final EmpresaService service;

    @PostMapping
    public ResponseEntity<EmpresaDto> cadastrar(@RequestBody EmpresaForm form, UriComponentsBuilder uriBuilder){
        EmpresaDto dto = service.cadastrar(form);
        URI uri = uriBuilder.path("/empresa/{id}").buildAndExpand(dto.getId()).toUri();
        return ResponseEntity.created(uri).body(dto);
    }
}
```
Note que  a classe também recebeu a anotação @RestController que faz com que o spring entenda que se trata de uma controller de nossa API.
    O método criado, recebe um formulário pelo corpo de sua requisição, logo trata-se de um POST e deve receber a anotação @PostMapping. Dentro dele, recebemos um form através da anotação no parâmetro @RequestBody e retornamos um ResponseEntity com o dto do objeto persisitdo através do método criado anterirormente.
    Para testar, vamos utilizar o postman para mandar uma requisição para a url: http://localhost:8080/empresa.
    `{
    "cnpj":"123443/323",
    "nome":"maria Tecidos"
}`
    Obtendo o seguinte retorno:
    ``{
    "id": 4,
    "cnpj": "123443/323",
    "nome": "maria Tecidos"
}``
    Como podemos ver, a empresa foi criada, e foi gerado um novo id único para ela.
    Seguindo a mesma Lógica, podemos criar métodos para listar, alterar e excluir dados de uma base de dados no mesmo endpoint de "/empresa" e utilizando os outros verbos do http, como GET, PUT e DELETE.

Caso queira, também pode assistir ao vídeo [Persistindo dados com o springboot](https://drive.google.com/file/d/1n4EP002bqabk6mTVLFQ1uw7IBVtQ3kb8/view?usp=sharing), por Anderson Araújo.

---

### Comunicação com Servidor

Depois de criar um projeto em flutter é necessário instalar o pacote Dio. O Dio é um cliente HTTP para Dart, que suporta interceptores, download de arquivo, timeout, entre outras funcões. Para instalar o pacote, deve ir no arquivo `pubspec.yaml` e adicionar a seguinte dependência:

```
dependencies:
  dio: ^3.0.10
```

Criando classe modelo para serializar os dados obtidos a partir do response das requisições:

```
class EnderecoModel {
  EnderecoModel(
      {required this.cep,
      required this.logradouro});

  String cep;
  String logradouro;

  factory EnderecoModel.fromJson(Map<String, dynamic> json) => EnderecoModel(
      cep: json['cep'],
      logradouro: json['logradouro']);

  Map<String, dynamic> toJson() => {
        "cep": cep,
        "logradouro": logradouro
      };
}
```


Criando método que realiza requisição assíncrona:


```
import 'package:dio/dio.dart';
import 'package:projeto_exemplo/model/endereco_model.dart';

class EnderecoRepository {
  Dio dio = Dio();

  Future<EnderecoModel> getEndereco({required String cep}) async {
    final response =
        await dio.get('https://viacep.com.br/ws/' + cep + '/json/');

    if (response.statusCode == 200) {
      return EnderecoModel.fromJson(response.data);
    } else {
      print(response);
      throw Exception("Falha ao carregar endereço");
    }
  }
}
```

Criando página para visualização dos dados:
    
```
import 'package:flutter/material.dart';
import 'package:projeto_exemplo/endereco/repository/endereco_repository.dart';
import 'package:projeto_exemplo/model/endereco_model.dart';

class EnderecoPage extends StatefulWidget {
  EnderecoPage({key}) : super(key: key);

  @override
  _EnderecoState createState() => _EnderecoState();
}
    
class _EnderecoState extends State<EnderecoPage> {
  EnderecoRepository httpService = EnderecoRepository();
  late Future<EnderecoModel> futureEndereco;

  @override
  void initState() {
    super.initState();
    futureEndereco = httpService.getEndereco(cep: "64006220");
  }

  TextEditingController buscaController = TextEditingController();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Buscar Endereço'),
      ),
      body: Container(
        width: double.infinity,
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            TextField(
              controller: buscaController,
              decoration: InputDecoration(
                border: OutlineInputBorder(),
                hintText: 'Digite o CEP',
              ),
            ),
            Center(
              child: FutureBuilder(
                builder: (context, snapshot) {
                  if (snapshot.hasData) {
                    EnderecoModel end = snapshot.data as EnderecoModel;
                    return Container(
                      child: Column(children: [
                        Text(
                          'Logradouro: ${end.logradouro}',
                          style: TextStyle(fontSize: 16.0),
                        ),
                        Text(
                          'Bairro: ${end.bairro}',
                          style: TextStyle(fontSize: 16.0),
                        ),
                        Text(
                          'Localidade: ${end.localidade}',
                          style: TextStyle(fontSize: 16.0),
                        ),
                        Text(
                          'UF: ${end.uf}',
                          style: TextStyle(fontSize: 16.0),
                        ),
                      ]),
                    );
                  } else {
                    return Text(
                      'Erro ao carregar endereço',
                      style: TextStyle(fontSize: 16.0),
                    );
                  }
                },
                future: futureEndereco,
              ),
            ),
            TextButton(
              onPressed: () => setState(() {
                futureEndereco =
                    httpService.getEndereco(cep: buscaController.text);
              }),
              child: Text(
                'Buscar Endereço',
                style: TextStyle(fontSize: 20),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```


Caso queira, também pode assistir ao vídeo [Tutorial Comunicação com servidor(Flutter com Dio)](https://drive.google.com/file/d/1AmDeJrIQ3uYeXeozzuaCs81njNwvyEVj/view?usp=sharing), por Rubem Eslley.

---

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

Caso queira, também pode assistir ao vídeo [Usando o Google Maps no Flutter](https://youtu.be/VXHfbj97n94), por Jhoisnáyra Vitória.