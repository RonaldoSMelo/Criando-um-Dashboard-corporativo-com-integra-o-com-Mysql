# Dashboard Corporativo com Integração MySQL e Power BI

![Imagem formacaosqlazure](image/formacaomysql.png)

## 📋 Sobre o Projeto

Este projeto consiste na criação de um dashboard corporativo utilizando **MySQL** como banco de dados e **Power BI** para análise e visualização de dados. O objetivo é demonstrar o processo completo de ETL (Extract, Transform, Load) e criação de relatórios interativos.

### 🎯 Objetivo
Criar um banco de dados corporativo, realizar a extração dos dados utilizando o Power BI e transformar os dados para torná-los adequados para a criação de relatórios e dashboards.

### 🛠️ Tecnologias Utilizadas
- **MySQL** - Banco de dados relacional
- **Power BI** - Ferramenta de Business Intelligence
- **SQL** - Linguagem de consulta estruturada

### 📁 Estrutura do Projeto
```
├── company.sql                           # Script de criação do banco de dados
├── insercao_de_dados_e_queries_sql.sql  # Scripts de inserção de dados
├── analisedeconstraints.pbix            # Arquivo do Power BI
├── image/                               # Imagens do processo
└── README.md                           # Documentação do projeto
```

## 🚀 Pré-requisitos
- MySQL Server instalado localmente
- Power BI Desktop
- Conhecimento básico em SQL

## 📊 Processo de Desenvolvimento

> **Nota**: Foi sugerida a criação de uma instância no Azure para hospedagem do banco de dados, porém devido à limitação de créditos, o banco foi criado e configurado localmente utilizando o script `company.sql`.

### 🔄 Etapas de Transformação de Dados no Power BI

Após a criação do banco de dados, os dados foram integrados com o Power BI e as seguintes transformações foram realizadas:

#### 1. 📋 Verificação de Cabeçalhos e Tipos de Dados
Os cabeçalhos e tipos de dados foram verificados e ajustados, pois o Power BI nem sempre sugere o tipo de dados mais adequado para os dados importados.

#### 2. 💰 Ajuste de Valores Monetários
Os valores monetários foram modificados para o tipo **Double Preciso** para garantir maior precisão nos cálculos financeiros.

#### 3. 🔍 Verificação de Valores Nulos
A existência de valores nulos foi verificada em todas as tabelas. Como não havia valores nulos relevantes, apenas as colunas desnecessárias criadas automaticamente pelo Power BI foram removidas.

#### 4. ✂️ Divisão de Colunas Complexas
A coluna complexa **address** da tabela **employee** foi dividida utilizando o caractere "-" como delimitador. Após a divisão, as colunas foram renomeadas para:
- **number** - Número do endereço
- **street** - Nome da rua  
- **city** - Cidade
- **state** - Estado

As colunas **street** e **number** foram reorganizadas e alguns valores foram substituídos (ex: "street fire-Oak") para remover colunas extras criadas pelo Power BI durante o processo de divisão.

**Coluna antes da divisão**
<p align="center" alt="Coluna antes da divisão">
<img 
    src="image/DividindoAddress01.png"
    width="800"  
/>
</p>

**Colunas após a divisão**
<p align="center" alt="Colunas após a divisão">
<img 
    src="image/AposDivisaoAddress02.png"
    width="800"  
/>
</p>

#### 5. 🔗 Mescla de Consultas - Employee e Department
Foi realizada a mescla de consultas entre as tabelas **employee** e **department** para criar uma nova tabela employee com os nomes dos departamentos associados aos colaboradores.

**Parâmetros da mescla:**
- Tabela base: **employee**
- Campos de referência: **Dno** (employee) ↔ **Dnumber** (department)
- Tipo de mescla: Inner Join

**Pós-processamento:**
- Exclusão das colunas **Dnumber** e demais colunas da tabela department
- Renomeação da coluna **Dname** para **Department** 

**Parâmetros da Mescla de Consultas**
<p align="center" alt="Parâmetros da Mescla de Consultas">
<img 
    src="image/MesclarEmpDept03.png"
    width="500"  
/>
</p>

**Resultado da Mescla de Consultas**
<p align="center" alt="Resultado da Mescla de Consultas">
<img 
    src="image/ResultadoMesclaEmpDept04.png"
    width="500"  
/>
</p>

#### 6. 👥 Associação de Colaboradores com Gerentes
Foi realizada a junção dos colaboradores com seus respectivos gerentes utilizando uma **auto-mescla** da tabela employee.

**Parâmetros da mescla:**
- Tabela base: **employee** (mesma tabela para origem e destino)
- Campo de ligação: **Super_Ssn** ↔ **Ssn**
- Objetivo: Associar cada colaborador ao seu gerente através do número de seguro social

**Parâmetros da Mescla de Consultas**
<p align="center" alt="Parâmetros da Mescla de Consultas">
<img 
    src="image/MesclaNomeGerente05.png"
    width="500"  
/>
</p>

**Resultado da Mescla de Consultas**
<p align="center" alt="Resultado da Mescla de Consultas">
<img 
    src="image/NomeGerentee06.png"
    width="500"  
/>
</p>

#### 7. 📝 Consolidação de Nomes
As colunas **Fname** (Nome) e **Lname** (Sobrenome) foram mescladas para criar uma única coluna com o nome completo dos colaboradores.

**Parâmetros da mescla:**
- Separador utilizado: **Espaço**
- Coluna resultante renomeada para: **Name**

**Parâmetros da Mescla de Colunas**
<p align="center" alt="Parâmetros da Mescla de Colunas">
<img 
    src="image/MesclaNomeSobrenomeParam07.png"
    width="400"  
/>
</p>

**Resultado da Mescla de Colunas**
<p align="center" alt="Resultado da Mescla de Colunas">
<img 
    src="image/MesclaColunaNomeSobrenomeResult08.png"
    width="500"  
/>
</p>

#### 8. 🏢 Consolidação de Departamentos e Localizações
Foi criada uma nova mescla de consultas entre as tabelas **department** e **dept_locations** para consolidar informações de departamentos e suas localizações.

**Parâmetros da mescla:**
- Tabelas: **department** ↔ **dept_locations**
- Campo de ligação: **Dnumber**
- Tabela resultante renomeada para: **dept_namelocation**

**Pós-processamento:**
- Remoção de colunas desnecessárias e duplicadas
- Mescla das colunas **Dname** e **Dlocation** para criar uma única coluna de referência

**Parâmetros da Mescla de Consultas**
<p align="center" alt="Parâmetros da Mescla de Consultas">
<img 
    src="image/MesclaDept-Dept_locationParam09.png"
    width="500"  
/>
</p>

**Resultado da Mescla de Consultas**
<p align="center" alt="Resultado da Mescla de Consultas">
<img 
    src="image/MesclaDept-Dept_locationResult10.png"
    width="500"  
/>
</p>

#### 9. ⚠️ Observação sobre Mescla vs. Acrescentar
No passo anterior foi utilizada a opção **"Mesclar Consultas"** ao invés de **"Acrescentar Consultas"**, pois existe uma coluna em comum (**Dnumber**) que permite combinar as duas tabelas de forma relacional.

#### 10. 📊 Agrupamento de Colaboradores por Gerente
Foi realizado o agrupamento das colunas **Manager** e **Employee** para quantificar quantos colaboradores existem por gerente, criando uma métrica de gestão organizacional.

**Objetivo:** Criar uma visualização que mostre a distribuição de colaboradores por gerente para análise de carga de trabalho e estrutura organizacional.  

**Parâmetros do Agrupamento de Colunas**
<p align="center" alt="Parâmetros do Agrupamento de Colunas">
<img 
    src="image/AgregManagerColaboradorParam11.png"
    width="500"  
/>
</p>

**Resultado do Agrupamento de Colunas**
<p align="center" alt="Resultado do Agrupamento de Colunas">
<img 
    src="image/AgregColunaManagerColaboradorResult12.png"
    width="500"  
/>
</p>

## 🚀 Como Executar o Projeto

### 1. Configuração do Banco de Dados
```sql
-- Execute o script de criação do banco
mysql -u root -p < company.sql

-- Execute o script de inserção de dados
mysql -u root -p < insercao_de_dados_e_queries_sql.sql
```

### 2. Conexão com Power BI
1. Abra o Power BI Desktop
2. Selecione **"Obter Dados"** → **"Banco de Dados"** → **"Banco de Dados MySQL"**
3. Configure a conexão com seu servidor MySQL local
4. Selecione as tabelas necessárias para análise

### 3. Aplicação das Transformações
Siga as etapas descritas acima para aplicar todas as transformações de dados no Power BI.

## 📈 Resultados Obtidos

Após todas as transformações, foram criadas as seguintes visualizações:

- **Dashboard de Funcionários**: Informações consolidadas dos colaboradores
- **Análise Departamental**: Distribuição de funcionários por departamento
- **Hierarquia Organizacional**: Relacionamento entre gerentes e colaboradores
- **Métricas de Gestão**: Quantidade de colaboradores por gerente

## 🎯 Conclusões

Este projeto demonstra o processo completo de:

1. **Extração** de dados de um banco MySQL
2. **Transformação** de dados no Power BI
3. **Criação** de visualizações interativas
4. **Análise** de dados corporativos

As transformações realizadas permitiram criar um modelo de dados mais limpo e organizado, facilitando a criação de dashboards e relatórios para tomada de decisão empresarial.

## 📚 Aprendizados

- Importância da limpeza e transformação de dados
- Técnicas de mescla e consolidação de tabelas
- Criação de hierarquias organizacionais
- Boas práticas de modelagem de dados no Power BI

## 👨‍💻 Autor

**Ronaldo S. Melo**
- GitHub: [@RonaldoSMelo](https://github.com/RonaldoSMelo)

---

> 💡 **Dica**: Este projeto pode ser expandido com mais visualizações, métricas de performance e integração com outras fontes de dados corporativos.
