# 🐾 Projeto Muttley — Backend Cadastro de Eventos

## Stack
- **Java 17** + **Spring Boot 3.2**
- **Spring Data JPA** + **Hibernate**
- **MySQL**
- **Lombok**
- **Maven**

---

## ⚙️ Configuração

### 1. Banco de dados
Crie o banco no MySQL:
```sql
CREATE DATABASE muttley_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 2. application.properties
Ajuste usuário/senha em:
```
src/main/resources/application.properties
```

### 3. Rodar
```bash
mvn spring-boot:run
```
Na primeira execução, o `DataInitializer` popula automaticamente:
- 15 tags de competências
- 5 tipos de certificado
- 4 palestrantes de exemplo
- 2 patrocinadores de exemplo

---

## 📁 Estrutura do Projeto

```
com.muttley/
├── MuttleyApplication.java        # Entry point
├── DataInitializer.java           # Seed de dados iniciais
├── entity/
│   ├── Evento.java                # Entidade principal
│   ├── TagCompetencia.java        # Tags para dropdown
│   ├── TipoCertificado.java       # Certificados para dropdown
│   ├── Palestrante.java           # Palestrantes (múltiplos por evento)
│   └── Patrocinador.java          # Patrocinadores (múltiplos por evento)
├── enums/
│   ├── TipoEvento.java            # PALESTRA, WORKSHOP, AULA_ABERTA...
│   └── ModalidadeEvento.java      # PRESENCIAL, REMOTO, HIBRIDO
├── repository/
│   ├── EventoRepository.java
│   ├── TagCompetenciaRepository.java
│   ├── TipoCertificadoRepository.java
│   ├── PalestranteRepository.java
│   └── PatrocinadorRepository.java
├── service/
│   ├── EventoService.java
│   ├── PalestranteService.java
│   ├── PatrocinadorService.java
│   └── TagCompetenciaService.java
├── controller/
│   ├── EventoController.java
│   ├── PalestranteController.java
│   ├── PatrocinadorController.java
│   ├── TagCompetenciaController.java
│   └── GlobalExceptionHandler.java
└── dto/
    ├── EventoRequestDTO.java      # Payload de entrada (POST/PUT)
    ├── EventoResponseDTO.java     # Payload de saída
    └── DropdownsEventoDTO.java    # Dados dos dropdowns
```

---

## 🗺️ Tabelas Geradas (JPA)

| Tabela                  | Descrição                                  |
|-------------------------|--------------------------------------------|
| `evento`                | Eventos cadastrados                        |
| `tag_competencia`       | Tags disponíveis para selecionar           |
| `tipo_certificado`      | Tipos de certificado disponíveis           |
| `palestrante`           | Cadastro de palestrantes                   |
| `patrocinador`          | Cadastro de patrocinadores                 |
| `evento_tag_competencia`| Tabela N:N evento ↔ tag                   |
| `evento_tipo_certificado`| Tabela N:N evento ↔ certificado          |
| `evento_palestrante`    | Tabela N:N evento ↔ palestrante            |
| `evento_patrocinador`   | Tabela N:N evento ↔ patrocinador           |

---

## 🔌 Endpoints

### 📋 Dropdowns (chame isso ao abrir o formulário)

```
GET /api/eventos/dropdowns
```
Retorna todos os dados necessários para popular o formulário de uma vez:
```json
{
  "tiposEvento":      [{ "valor": "PALESTRA", "label": "Palestra" }],
  "modalidades":      [{ "valor": "PRESENCIAL", "label": "Presencial" }],
  "tags":             [{ "id": 1, "nome": "Soft Skills", "areaConhecimento": "..." }],
  "tiposCertificado": [{ "id": 1, "nome": "Participação", "pontosConcedidos": 1 }],
  "palestrantes":     [{ "id": 1, "nome": "Prof. João", "titulo": "Professor" }],
  "patrocinadores":   [{ "id": 1, "nome": "Google", "nivelPatrocinio": "Ouro" }]
}
```

---

### 📅 Eventos

| Método | Rota                | Descrição              |
|--------|---------------------|------------------------|
| GET    | `/api/eventos`      | Lista todos            |
| GET    | `/api/eventos/{id}` | Busca por ID           |
| POST   | `/api/eventos`      | Cadastra novo evento   |
| PUT    | `/api/eventos/{id}` | Atualiza evento        |
| DELETE | `/api/eventos/{id}` | Soft delete            |

**POST /api/eventos — Body de exemplo:**
```json
{
  "titulo": "Workshop de Redes de Computadores",
  "descricao": "Evento prático sobre redes...",
  "tipoEvento": "WORKSHOP",
  "modalidade": "PRESENCIAL",
  "dataInicio": "2026-06-10T19:00:00",
  "dataFim": "2026-06-10T22:00:00",
  "local": "Auditório Fatec — Sala 101",
  "disciplinaRelacionada": "Redes de Computadores",
  "semestreReferencia": "2026.1",
  "eForum": false,
  "concedeMedalhaEspecial": true,
  "pontosParticipacao": 5,
  "tagIds": [3, 9],
  "tipoCertificadoIds": [3],
  "palestranteIds": [1, 2],
  "patrocinadorIds": [1]
}
```

---

### 👤 Palestrantes

| Método | Rota                     | Descrição            |
|--------|--------------------------|----------------------|
| GET    | `/api/palestrantes`      | Lista todos ativos   |
| GET    | `/api/palestrantes/{id}` | Busca por ID         |
| POST   | `/api/palestrantes`      | Cadastra             |
| PUT    | `/api/palestrantes/{id}` | Atualiza             |
| DELETE | `/api/palestrantes/{id}` | Soft delete          |

---

### 🏢 Patrocinadores

| Método | Rota                      | Descrição            |
|--------|---------------------------|----------------------|
|GET     | `/api/patrocinadores`     | Lista todos ativos   |
|POST    | `/api/patrocinadores`     | Cadastra             |
|PUT     | `/api/patrocinadores/{id}`| Atualiza             |
|DELETE  | `/api/patrocinadores/{id}`| Soft delete          |

---

### 🏷️ Tags de Competência

| Método | Rota            | Descrição          |
|--------|-----------------|--------------------|
| GET    | `/api/tags`     | Lista todas ativas |
| POST   | `/api/tags`     | Cadastra nova tag  |
| DELETE | `/api/tags/{id}`| Soft delete        |

---

## 💡 Como o Frontend deve usar

```javascript
// 1. Ao abrir o formulário, chame apenas este endpoint:
const { data } = await axios.get('/api/eventos/dropdowns');

// 2. Popule os dropdowns:
//    data.tiposEvento      → select "Tipo do Evento"
//    data.modalidades      → select "Modalidade"
//    data.tags             → chips/multiselect "Tags de Competências"
//    data.tiposCertificado → select "Tipo de Certificado"
//    data.palestrantes     → multiselect "Palestrantes" (múltiplos!)
//    data.patrocinadores   → multiselect "Patrocinadores" (múltiplos!)

// 3. Ao submeter, envie os IDs:
await axios.post('/api/eventos', {
  titulo: "...",
  tipoEvento: "WORKSHOP",      // string do enum
  modalidade: "PRESENCIAL",
  tagIds: [1, 3],              // array de IDs
  palestranteIds: [2, 5],      // array de IDs (múltiplos)
  patrocinadorIds: [1],        // array de IDs (múltiplos)
  ...
});
```
