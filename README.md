#  Desafio de Projeto - Estacionamento (DIO .NET Fundamentals)

Este repositório contém a solução para o desafio de projeto da **Trilha .NET - Fundamentos** da [Digital Innovation One (DIO)](https://www.dio.me).

##  Descrição do Desafio
O objetivo do desafio foi criar um sistema para gerenciar um estacionamento.  
O sistema deve permitir cadastrar, remover e listar veículos, além de calcular o valor a ser pago pelo tempo de permanência.

Este projeto consolida os conhecimentos adquiridos no módulo de **Fundamentos do .NET**.

---

##  Requisitos do Projeto

A classe principal `Estacionamento` deveria conter:

- **Variáveis**
  - `precoInicial` (decimal): valor cobrado na entrada.
  - `precoPorHora` (decimal): valor cobrado por hora.
  - `veiculos` (List<string>): lista contendo as placas dos veículos estacionados.

- **Métodos**
  - `AdicionarVeiculo`: recebe a placa e adiciona na lista de veículos.
  - `RemoverVeiculo`: verifica se o veículo está estacionado, solicita a quantidade de horas e calcula o valor total a pagar.
  - `ListarVeiculos`: lista todos os veículos estacionados, ou informa que não há veículos.

- **Menu Interativo**
  - Cadastrar veículo  
  - Remover veículo  
  - Listar veículos  
  - Encerrar  

---

##  Como Executar o Projeto


1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git
   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git
