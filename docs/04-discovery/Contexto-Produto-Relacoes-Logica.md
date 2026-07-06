# Contexto, Relações, Jornada de Usuário, Conceito do Produto e Lógica do Sistema

**Versão:** Maio 2026  
**Âmbito:** Clínica privada no Peru  
**Stack:** Laravel 12 (PHP 8.2), MySQL, AdminLTE (Blade), API REST, Hostinger

---

## 1. Contexto do Produto

### 1.1 O Problema

Clínicas privadas de médio porte no Peru operam com processos fragmentados: fichas em papel, planilhas desconectadas e sistemas isolados por área. Isso gera:

- Duplicidade de registros de pacientes
- Perda de tempo na busca de histórico clínico
- Erros em prescrições e diagnósticos por falta de informação consolidada
- Relatórios administrativos tardios e imprecisos
- Dificuldade de rastreabilidade entre atendimento, insumos e faturamento

### 1.2 A Solução

O **Sistema Hospitalar** é uma plataforma web integrada que digitaliza e centraliza o ciclo completo de atendimento clínico:

```
Admissão → Triagem → Consulta Médica → Diagnóstico → Prescrição → Alta → Relatório
```

A arquitetura é dividida em dois projetos Laravel separados que se comunicam via API REST:

| Projeto | Tecnologia | Função |
|---|---|---|
| `sistema-hospitalar` | Laravel 12 + Sanctum | Backend API REST |
| `sistema-hospitalar-front` | Laravel + AdminLTE (Blade) | Frontend (proxy para a API) |

### 1.3 Contexto Técnico

- **Ambiente de desenvolvimento:** Windows + XAMPP (MySQL local)
- **Produção:** Hostinger (PHP 8.2, MySQL)
- **Autenticação:** Laravel Sanctum (Bearer Token), sessão no frontend
- **Autorização:** RBAC com dois níveis — `CheckRole` (perfil) + `VerificarPermiso` (granular por recurso)
- **Frontend:** Blade + AdminLTE 3, layouts separados por perfil de usuário
- **Comunicação:** O frontend atua como proxy — todas as chamadas ao backend passam por controllers `*ProxyController`

---

## 2. Conceito do Produto

### 2.1 Visão

> Uma plataforma única que elimina o papel e a fragmentação, dando a cada profissional da clínica a informação certa, no momento certo, com rastreabilidade completa.

### 2.2 Proposta de Valor por Perfil

| Perfil | Proposta de Valor |
|---|---|
| **Médico** | Acesso rápido ao histórico do paciente, registro estruturado da consulta, prescrição digital e agenda do dia em um único lugar |
| **Recepcionista** | Admissão guiada com busca por DNI, sem duplicidade, com visibilidade do status de cada paciente |
| **Enfermagem** | Registro digital de sinais vitais vinculado diretamente à admissão ativa |
| **Administrador** | Dashboard com KPIs em tempo real, relatórios exportáveis e controle de usuários/permissões |
| **Paciente** | (MVP3) Portal de acesso a consultas, receitas e resultados de exames |

### 2.3 Módulos do Sistema (estado atual)

| Módulo | Status | Perfis que usam |
|---|---|---|
| Autenticação e Sessão | ✅ Entregue | Todos |
| Gestão de Pacientes | ✅ Entregue | Admin, Recepcionista |
| Gestão de Médicos | ✅ Entregue | Admin |
| Admissões | ✅ Entregue | Admin, Recepcionista, Médico |
| Sinais Vitais | ✅ Entregue | Admin, Médico |
| Consulta Médica (HCE) | ✅ Entregue | Médico |
| Diagnósticos | ✅ Entregue | Médico |
| Prescrição / Receita | ✅ Entregue | Médico |
| Exames e Resultados | ✅ Entregue | Médico, Admin |
| Encaminhamento | ✅ Entregue | Médico |
| Dashboard / KPIs | ✅ Entregue | Admin |
| Catálogos (especialidades, convênios, etc.) | ✅ Entregue | Admin |
| Relatórios por perfil | ✅ Entregue | Médico, Recepcionista |
| Portal do Paciente | 🔜 MVP3 | Paciente |
| Faturamento | 🔜 MVP3 | Admin |
| Notificações automáticas | 🔜 MVP3 | Todos |

---

## 3. Relações entre Entidades

### 3.1 Diagrama de Relações (alto nível)

```
users (pacientes / médicos / staff)
  │
  ├─── admisiones ──────────────────────────────────────────────┐
  │       │                                                      │
  │       ├── signos_vitales (1:1 por admissão)                 │
  │       │                                                      │
  │       ├── admisiones_diagnosticos (N:N → diagnosticos)      │
  │       │                                                      │
  │       ├── recetas_medicas                                    │
  │       │       └── recetas_medicamentos (N:N → medicamentos) │
  │       │                                                      │
  │       ├── resultados_examenes (N:N → examenes)              │
  │       │                                                      │
  │       └── destino_final (FK → destinos_finales)             │
  │                                                              │
  ├─── medicos_especialidades (N:N → especialidades)            │
  │                                                              │
  ├─── historial_convenios (troca de convênio)                  │
  │                                                              │
  └─── permisos (por perfil e recurso)                          │
                                                                 │
convenios ───────────────────────────────────────────────────────┘
  (vinculado à admissão e ao paciente)
```

### 3.2 Entidade Central: `users`

Todos os atores do sistema (pacientes, médicos, recepcionistas, enfermagem, administradores) são registrados na tabela `users`, diferenciados pelo campo `id_perfil`:

| id_perfil | Papel |
|---|---|
| 1 | Administrador Global |
| 2 | Administrador App |
| 3 | Gerente |
| 4 | Recepcionista |
| 5 | Médico |
| 6 | Enfermagem |
| 7 | Paciente |

### 3.3 Entidade Central: `admisiones`

A admissão é o **episódio de atendimento**. Ela conecta:
- O **paciente** (quem é atendido)
- O **médico** (quem atende)
- O **usuário** que registrou (recepcionista ou admin)
- O **convênio** (seguro/plano de saúde)
- A **especialidade** do atendimento
- Todos os registros clínicos: sinais vitais, diagnósticos, receitas, exames, destino final

**Estados de uma admissão:**

```
Pendiente → En curso → Completado
                    ↘ Cancelado
```

### 3.4 Relações de Autorização

O sistema usa dois níveis de controle de acesso:

1. **CheckRole** — verifica `id_perfil` do usuário autenticado. Bloqueia com HTTP 403 se o perfil não tiver acesso.
2. **VerificarPermiso** — consulta a tabela `permisos` para verificar permissões granulares (`puede_crear`, `puede_listar`, `puede_ver`, `puede_editar`, `puede_eliminar`) por recurso. O perfil `id=1` (Admin Global) tem acesso irrestrito.

---

## 4. Jornada de Usuário

### 4.1 Jornada Completa: Admissão → Alta

```
[Paciente chega à clínica]
        │
        ▼
[Recepcionista]
  1. Busca paciente por DNI ou nome
  2. Se não existe → cria ficha mínima
  3. Cria admissão: vincula médico, especialidade, convênio
  4. Estado: "Pendiente"
        │
        ▼
[Médico — Agenda do Dia]
  5. Visualiza lista de admissões do dia
  6. Seleciona admissão → inicia consulta
  7. Estado muda para "En curso"
        │
        ▼
[Médico — Tela de Atendimento]
  8. Registra sinais vitais (ou confirma os já registrados)
  9. Preenche anotações médicas (anamnese, exame físico, plano)
  10. Adiciona diagnósticos (CID-10 ou texto livre)
  11. Solicita exames (se necessário)
  12. Emite receita médica com medicamentos e posologia
  13. Define encaminhamento / destino final
  14. Finaliza consulta
        │
        ▼
[Sistema]
  15. Estado da admissão muda para "Completado"
  16. Dados ficam disponíveis para relatórios e histórico
        │
        ▼
[Administrador — Dashboard]
  17. Visualiza KPIs: admissões por estado, por médico, por convênio
  18. Exporta relatórios
```

### 4.2 Jornada do Médico (detalhada)

A tela de atendimento (`/medico/consultas/{admisionId}/atender`) é o coração do sistema para o médico. Ela carrega em abas:

| Aba | Conteúdo | Endpoint Backend |
|---|---|---|
| Dados do Paciente | Informações básicas + histórico | `GET /api/medico/consultas/{id}/atencion` |
| Sinais Vitais | Formulário de registro/edição | `POST /api/medico/admisiones/{id}/signos-vitales` |
| Anotações | Anamnese, exame físico, plano | `PUT /api/medico/consultas/{id}/anotaciones` |
| Diagnósticos | Busca CID-10 + seleção múltipla | `PUT /api/medico/consultas/{id}/diagnosticos` |
| Exames | Solicitação de exames | `PUT /api/medico/consultas/{id}/examenes` |
| Receita | Medicamentos + posologia | `PUT /api/medico/consultas/{id}/receta` |
| Encaminhamento | Destino final + motivo | `PUT /api/medico/consultas/{id}/encaminamiento` |

### 4.3 Jornada da Recepcionista (detalhada)

```
/recepcionista/dashboard
  └── /recepcionista/pacientes/buscar  → busca por DNI/nome
  └── /recepcionista/pacientes/criar   → novo paciente
  └── /recepcionista/admisiones/criar  → nova admissão
  └── /recepcionista/admisiones        → lista de admissões do dia
  └── /recepcionista/reportes/diario   → relatório diário
```

### 4.4 Jornada do Administrador (detalhada)

```
/dashboard (admin)
  ├── KPIs em tempo real (admissões, pacientes, médicos)
  ├── Gráficos: admissões por estado, por convênio, por distrito
  ├── /pacientes     → CRUD completo
  ├── /medicos       → CRUD + especialidades
  ├── /admisiones    → visão geral + detalhes
  ├── /usuarios      → gestão de usuários e senhas
  ├── /convenios     → planos de saúde
  ├── /diagnosticos  → catálogo CID-10
  ├── /medicamentos  → catálogo de medicamentos
  ├── /examenes      → catálogo de exames
  └── /perfiles      → perfis e permissões
```

---

## 5. Lógica do Sistema

### 5.1 Fluxo de Autenticação

```
[Frontend] POST /login (email + password)
    │
    ▼
[Backend API] Valida credenciais → gera Bearer Token (Sanctum)
    │
    ▼
[Frontend] Armazena token na sessão PHP
    │
    ▼
[Todas as requisições subsequentes]
  Frontend → ProxyController → Backend API (com Authorization: Bearer {token})
```

### 5.2 Padrão Proxy (Frontend → Backend)

O frontend **não acessa o banco de dados diretamente**. Cada módulo tem um `*ProxyController` que:
1. Recebe a requisição do Blade/JS
2. Adiciona o token da sessão
3. Faz a chamada HTTP para o backend via `Http::withToken()`
4. Retorna a resposta ao frontend

```php
// Exemplo simplificado de ProxyController
$response = Http::withToken(session('token'))
    ->acceptJson()
    ->get($apiUrl . '/admisiones');
return $response->json();
```

### 5.3 Lógica de Cálculo de IMC

O `SignoVitalController` calcula automaticamente o IMC quando `peso` e `talla` são fornecidos mas `imc` não vem no request:

```
IMC = peso_kg / (talla_m²)
```

O cálculo é feito dentro de uma `DB::transaction` que também atualiza os `sintomas` na admissão vinculada.

### 5.4 Lógica de Consulta Médica (HCE)

A consulta médica segue um fluxo de **salvamento progressivo por seção**. Cada aba salva independentemente via `PUT`, permitindo que o médico salve parcialmente e continue depois:

```
iniciar (POST) → timestamp de início registrado
    │
    ├── anotaciones (PUT) → salva anamnese/exame/plano
    ├── diagnosticos (PUT) → salva lista de diagnósticos
    ├── examenes (PUT) → salva exames solicitados
    ├── receta (PUT) → salva receita com medicamentos
    └── encaminamiento (PUT) → salva destino final
    │
finalizar (POST) → estado da admissão → "Completado"
```

### 5.5 Lógica de Permissões

```
Requisição chega ao backend
    │
    ├── Middleware auth:sanctum → valida token
    │
    ├── Middleware CheckRole → verifica id_perfil
    │       └── Se perfil não permitido → HTTP 403
    │
    └── Middleware VerificarPermiso → consulta tabela permisos
            └── Se sem permissão → HTTP 403
            └── Se id_perfil = 1 (Admin Global) → passa sempre
```

### 5.6 Lógica de Cache no Dashboard

As métricas do dashboard usam `Cache::remember` com TTL de 300 segundos (5 minutos) para evitar queries pesadas repetidas em tempo real.

### 5.7 Histórico de Convênio

Toda troca de convênio de um paciente é registrada em `historial_convenios` com:
- `id_convenio_anterior` (nullable)
- `id_convenio_nuevo`
- `fecha_cambio`
- `iscurrent` (boolean — apenas um registro ativo por vez)

### 5.8 Soft Delete

Todos os recursos usam `active = false` em vez de exclusão física. Nenhum registro é deletado do banco de dados. Isso garante rastreabilidade e auditoria completa.

---

## 6. Personas e Pontos de Dor

| Persona | Objetivos | Pontos de Dor | O sistema resolve |
|---|---|---|---|
| **Médico** | Acesso rápido ao histórico; prescrever com segurança | Informação dispersa; tempo perdido buscando dados | Ficha unificada por admissão; prescrição digital; agenda do dia |
| **Recepcionista** | Registrar admissões sem duplicidade | Duplicação de dados; difícil localizar admissões abertas | Busca por DNI; validação automática; fluxo guiado |
| **Enfermagem** | Registrar sinais vitais vinculados à admissão | Formulários em papel; demora para compartilhar com médico | Formulário digital direto na admissão |
| **Administrador** | Visibilidade de operações; auditoria | Relatórios manuais e tardios | Dashboard com KPIs em tempo real; exportação |
| **Paciente** | Atendimento ágil; não repetir dados | Esperas longas; pouca visibilidade | (MVP3) Portal de acesso a consultas e receitas |

---

## 7. Decisões de Arquitetura

| Decisão | Justificativa |
|---|---|
| Backend e frontend separados | Permite escalar e manter cada camada independentemente; facilita futura integração com mobile ou outros clientes |
| Padrão Proxy no frontend | Centraliza autenticação e tratamento de erros; o frontend nunca expõe o token ao browser |
| Sanctum (Bearer Token) | Simples, stateless, adequado para API REST; sem overhead de OAuth para uso interno |
| AdminLTE + Blade | Componentes prontos para sistemas administrativos; curva de aprendizado baixa para a equipe |
| Soft Delete universal | Rastreabilidade e auditoria; conformidade com regulamentações de dados clínicos |
| Cache no dashboard | Queries de agregação são pesadas; 5 minutos de cache é aceitável para KPIs operacionais |
| Layouts separados por perfil | UX adaptada a cada papel; médico vê diferente do admin e da recepcionista |

---

## 8. Bugs Conhecidos (estado atual)

| Arquivo | Problema | Impacto |
|---|---|---|
| `RecetaMedicaController@destroy` | Typo: `ReceteMedica` (falta o 'a') | Erro 500 ao deletar receita |
| `DiagnosticoController@show` e `@update` | `if ($diagnostico->active = false)` usa `=` em vez de `==` | Condição sempre falsa |
| `RecetaMedicaController@show` e `@update` | Mesmo problema `=` vs `==` | Condição sempre falsa |
| `PermisoController@update` | Mesmo problema `=` vs `==` | Condição sempre falsa |
| `UserController@destroy` | Busca `Perfil::findOrFail($id)` em vez de `User::findOrFail($id)` | Erro ao desativar usuário |
| `UserController@contadorEnfermeras` | Sintaxe incorreta do Eloquent no `where` | Contagem incorreta |
| `routes/api.php` | Rota `POST /admisiones/salvar` declarada 3 vezes | Conflito de rotas |

---

## 9. Roadmap

### MVP1 (Entregue)
- Pacientes, médicos, admissões, sinais vitais
- Consulta médica com diagnósticos, receitas e exames
- Dashboard com KPIs básicos
- Relatórios por perfil
- RBAC com permissões granulares

### MVP2 (Em andamento)
- Correção dos bugs conhecidos
- Estabilização da API (contratos consistentes)
- Melhorias de UX no fluxo médico
- Exportação PDF/Excel nos relatórios
- Otimização de performance (índices, paginação)

### MVP3 (Planejado)
- Portal do paciente (citas, resultados, receitas)
- Notificações automáticas (email/SMS)
- Faturamento integrado
- Prescrição eletrônica com assinatura digital
- Histórico clínico longitudinal
- Integração com laboratórios externos
- Análise preditiva de demanda

---

**Arquivo:** `docs/04-discovery/Contexto-Produto-Relacoes-Logica.md`
