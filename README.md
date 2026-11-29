<div align="center">

# 📚 EduEnsino

**Sistema de gestão escolar no terminal: alunos, turmas, notas, faltas e relatório final.**

![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Interface](https://img.shields.io/badge/interface-terminal%20(CLI)-black?style=for-the-badge)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green?style=for-the-badge)

</div>

---

## 🎯 Objetivo

O EduEnsino simula um sistema escolar simples. Ele permite cadastrar e acompanhar informações acadêmicas dos alunos de forma prática, direto no terminal, e foi criado como projeto de aprendizagem em Python.

## ✨ Funcionalidades

O menu principal tem 6 opções:

| Opção | Módulo | O que faz |
| :---: | --- | --- |
| **1** | 👨‍🎓 Aluno | Ver alunos cadastrados, adicionar à turma e remover |
| **2** | 🏫 Turma | Criar e excluir turmas |
| **3** | 📝 Notas e Faltas | Lançar as notas dos 4 bimestres por disciplina e registrar faltas |
| **4** | 📖 Disciplinas | Ver as disciplinas e alterar nomes |
| **5** | 📊 Relatório final | Média, frequência e situação (aprovado ou reprovado) |
| **6** | 🚪 Sair | Encerra o sistema |

**Disciplinas de partida:** Língua Portuguesa, Matemática, Geografia e História.

## ▶️ Como executar

Você só precisa do [Python 3](https://www.python.org/downloads/) instalado.

```bash
git clone https://github.com/rodrigocode2/eduensino-.git
cd eduensino-
python codigo
```

> O programa principal está no arquivo `codigo`. Se preferir, renomeie para `eduensino.py` e rode `python eduensino.py`.

## 🗂️ Como os dados são guardados

Os dados ficam em memória, em listas e dicionários. Cada aluno segue este formato:

```python
{
    "nome": "Ana",
    "notas":  {"1": [10, 10, 10, 10], "2": [], "3": [], "4": []},
    "faltas": {"1": 0, "2": 0, "3": 0, "4": 0}
}
```

As chaves `"1"` a `"4"` são as disciplinas, e cada lista de notas guarda os 4 bimestres.

> ⚠️ Como não há arquivo ou banco de dados, **os dados voltam ao padrão sempre que o programa fecha**.

## 🧠 Conceitos aplicados

`variáveis` · `condicionais (if / elif / else)` · `laços (for / while)` · `funções` · `listas e dicionários` · `manipulação de dados` · `cálculo de médias` · `organização de código`

## 🔮 Próximos passos

- [ ] Salvar os dados em arquivo JSON
- [ ] Usar banco de dados SQLite
- [ ] Criar uma interface gráfica
- [ ] Login de usuários e vários professores
- [ ] Exportar relatórios em PDF
- [ ] Histórico acadêmico completo

## 👥 Autores

Projeto em grupo, desenvolvido por:

- Samuel Pereira
- Cláudia Beatriz
- José Augusto
- [Rodrigo Nunes](https://github.com/rodrigocode2)

## 📄 Licença

Distribuído sob a licença **MIT**, de uso livre para estudo. Veja o arquivo [`LICENSE`](LICENSE).
