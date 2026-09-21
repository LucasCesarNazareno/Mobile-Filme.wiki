### Tela Dados Técnicos

<img width="414" height="742" alt="WhatsApp Image 2026-09-02 at 20 54 30" src="https://github.com/user-attachments/assets/239fc77e-97c0-46b7-a9bf-4364e7514d20" />

Explicação tela dados:
A tela apresenta informações como ano, duração, direção, roteiro, orçamento e nota.

- Scaffold ciar a extrutura basica da tela usaremos para mudar a cor do fundo
- SingleChildScrollView usaremos pra criar uma barra de rolagem na tela
- Text usaremos para criar o titulo e os textos da pagina
- AppBar usaremos pra criar uma barra de navegação no topo da tela pra poder voltar a pagina anterior
- Image.asset usaremos para por as imagens ilustrativas da pagina
- Row usaremos para organizar as imagens e o texto na horizontal
- Column usaremos para deixar os elementos como os textos e imagens organizados na vertical
- Container usaremos pra criar uma caixa azul envolta dos textos do enredo

### Classes...
- Classe DadosPage: É responsável pela tela de dados técnicos.
- Método build(): É responsável por montar os elementos da tela.
- Atributos de imagem: Os caminhos das imagens são utilizados pelo Image.asset para carregar os arquivos presentes na pasta img.

### Código do dados 

import 'package:flutter/material.dart';

class DadosPage extends StatelessWidget {
  const DadosPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Dados Técnicos"),
        backgroundColor: const Color(0xFF153b6d),
        foregroundColor: Colors.white,
        elevation: 1,
      ),
      backgroundColor: const Color(0xFF0CC0DF),
      body: SingleChildScrollView(
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Center(
              child: Image.asset(
                'img/telaDados.jpg',
              ),
            ),

            const SizedBox(height: 20),

            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 16.0),
              child: Row(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Expanded(
                    child: Container(
                      decoration: BoxDecoration(
                        color: Color(0xFF153b6d),
                        borderRadius: BorderRadius.circular(15),
                      ),
                      padding: const EdgeInsets.all(12.0),
                      child: const Text(
                        "Direção: Wolfgang Petersen\n\n"
                        "Ano de Lançamento: 05/10/1984\n\n"
                        "Nota: 7.3\n\n"
                        "Países de Origem: Alemanha Ocidental e Estados Unidos\n\n"
                        "Duração: 1 hora e 42 minutos\n\n"
                        "Orçamento Estimado: US\$ 25 a 27 milhões\n\n"
                        "Roteiro: Wolfgang Petersen e Robert Easton (baseado no livro de Michael Ende)\n\n"
                        "Elenco Principal: Noah Hathaway (Atreyu), Barret Oliver (Bastian), Tami Stronach (Imperatriz Criança) e Gerald McRaney (Senhor Koreander)",
                        textAlign: TextAlign.justify,
                        style: TextStyle(
                          color: Colors.white,
                          fontSize: 14,
                          height: 1.4,
                        ),
                      ),
                    ),
                  ),

                  const SizedBox(width: 10),

                  ClipRRect(
                    borderRadius: BorderRadius.circular(12),
                    child: Image.asset(
                      'img/Falkor.png',
                    ),
                  ),
                ],
              ),
            ),

            const SizedBox(height: 30),
          ],
        ),
      ),
    );
  }
}