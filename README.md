# Projeto Olist: análise de e-commerce com SQL e Python

Análise de cerca de 100 mil pedidos de um marketplace brasileiro, organizada em **arquitetura medalhão** (bronze → silver → gold) e com um dashboard final.

**Status:** em andamento. Etapa atual: bronze.

## Perguntas de negócio

Rascunho, para ajustar conforme o curso avança:

- Quais categorias e estados mais vendem?
- O atraso na entrega derruba a nota do cliente?
- Como o faturamento evolui mês a mês?
- Como os clientes pagam (cartão, boleto, parcelas)?

## Dados

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), publicado pela Olist no Kaggle sob a licença CC BY-NC-SA 4.0 (uso não comercial, com atribuição e compartilhamento pela mesma licença). Os CSVs não ficam neste repositório: baixe pelo link e coloque em `data/raw/`.

## Estrutura

```
projeto-olist/
├── README.md
├── requirements.txt
├── 01_bronze.ipynb
├── data/
│   ├── raw/        # CSVs do Kaggle (não vão pro GitHub)
│   └── olist.db    # banco SQLite criado pelo notebook (não vai pro GitHub)
├── sql/            # próximas etapas: silver.sql e gold.sql
└── dashboard/      # etapa final
```

## Como rodar

1. Instale, nessa ordem:
   - **Python 3.11 ou mais novo** (python.org/downloads). No Windows, marque "Add python.exe to PATH" no instalador.
   - **VS Code** (code.visualstudio.com) com as extensões **Python** e **Jupyter**.
   - **Git** (git-scm.com).
2. Crie a pasta `data/raw/` e extraia nela os CSVs baixados do Kaggle.
3. No terminal, dentro da pasta do projeto, crie o ambiente virtual e instale as dependências:

   ```
   python -m venv .venv
   .venv\Scripts\Activate.ps1     # Windows (PowerShell)
   source .venv/bin/activate      # Mac/Linux
   pip install -r requirements.txt
   ```

   No Windows, se `python` não funcionar, use `py`. Se o PowerShell bloquear a ativação, rode `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` e tente de novo.
4. Abra a pasta no VS Code, abra `01_bronze.ipynb`, escolha o kernel `.venv` (canto superior direito) e execute todas as células.

## Etapas

- [ ] 1. Perguntas de negócio
- [ ] 2. Bronze (`01_bronze.ipynb`)
- [ ] 3. Silver
- [ ] 4. Gold
- [ ] 5. Análise e gráficos
- [ ] 6. Dashboard
- [ ] 7. Conclusões
- [ ] 8. Publicação (GitHub e LinkedIn)
