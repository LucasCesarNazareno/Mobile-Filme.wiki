
### Tela Elenco

<img width="417" height="743" alt="WhatsApp Image 2026-09-02 at 20 54 57" src="https://github.com/user-attachments/assets/7bd4137e-6262-44be-8733-e00e2f2c85c0" />

Explicação tela elenco:
A tela apresenta os personagens, as pessoas que interpretam eles e outras informações relacionadas ao elenco.

- Scaffold ciar a extrutura basica da tela usaremos para mudar a cor do fundo
- SingleChildScrollView usaremos pra criar uma barra de rolagem na tela
- Text usaremos para criar o titulo e os textos da pagina
- AppBar usaremos pra criar uma barra de navegação no topo da tela pra poder voltar a pagina anterior
- Image.asset usaremos para por as imagens da pagina
- Column usaremos para deixar as imagens e textos organizados na vertical
- Navigator.push/MaterialPageRoute usaremos para clicar nas imagens do menu para navegarmos para a pagina escolido
- Row usaremos para organizar as imagens e o texto na horizontal
- Container usaremos pra criar uma caixa azul envolta dos textos do enredo
### Classes...

- Classe ElencoPage: É responsável pela tela do elenco.
- Classe _ElencoPageState: Controla o estado da tela e os dados carregados do JSON.
- Atributo elenco: List elenco = [];
É utilizado para armazenar a lista de atores carregada do arquivo JSON.
- Método initState(): É executado quando a tela é iniciada e chama o método responsável por carregar os dados.
- Método carregarJson(): É responsável por carregar o arquivo assets/elenco.json.
- rootBundle.loadString(): É utilizado para ler o conteúdo do arquivo JSON.
- json.decode(): É utilizado para transformar os dados do JSON em uma lista que pode ser utilizada pelo aplicativo.
- setState(): Atualiza a tela depois que os dados são carregados.
- ator["imagem"]: Utilizado para pegar a imagem de cada ator.
- ator["nome"]: Utilizado para pegar o nome do personagem.
- ator["ator"]: Utilizado para pegar o nome do ator.
- ator["filmes"]: Utilizado para pegar os filmes relacionados ao ator.
- ator["nascimento"]: Utilizado para pegar a data de nascimento.

### Código do elenco

import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

class ElencoPage extends StatefulWidget {
  const ElencoPage({super.key});

  @override
  State<ElencoPage> createState() => _ElencoPageState();
}

class _ElencoPageState extends State<ElencoPage> {
  List elenco = [];

  @override
  void initState() {
    super.initState();
    carregarJson();
  }

  Future<void> carregarJson() async {
    String dados =
        await rootBundle.loadString('assets/elenco.json');

    setState(() {
      elenco = json.decode(dados);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Elenco"),
        backgroundColor: const Color(0xFF153b6d),
        foregroundColor: Colors.white,
      ),
      backgroundColor: const Color(0xFF0CC0DF),
      body: SingleChildScrollView(
        child: Column(
          children: [
            Center(
              child: Image.asset(
                'img/telaElenco.jpg',
              ),
            ),

            const SizedBox(height: 20),

            ...elenco.map((ator) {
              return Padding(
                padding: const EdgeInsets.symmetric(
                  horizontal: 16,
                  vertical: 8,
                ),
                child: Container(
                  decoration: BoxDecoration(
                    color: const Color(0xFF153b6d),
                    borderRadius: BorderRadius.circular(15),
                  ),
                  padding: const EdgeInsets.all(12),
                  child: Row(
                    crossAxisAlignment:
                        CrossAxisAlignment.start,
                    children: [
                      ClipRRect(
                        borderRadius:
                            BorderRadius.circular(10),
                        child: Image.asset(
                          ator["imagem"],
                          width: 100,
                          height: 130,
                          fit: BoxFit.cover,
                        ),
                      ),

                      const SizedBox(width: 12),

                      Expanded(
                        child: Text(
                          "Personagem: ${ator["nome"]}\n\n"
                          "Ator: ${ator["ator"]}\n\n"
                          "Filmes: ${ator["filmes"]}\n\n"
                          "Nascimento: ${ator["nascimento"]}",
                          style: const TextStyle(
                            color: Colors.white,
                            fontSize: 14,
                            height: 1.4,
                          ),
                        ),
                      ),
                    ],
                  ),
                ),
              );
            }),

            const SizedBox(height: 30),
          ],
        ),
      ),
    );
  }
}