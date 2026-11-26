# Nexus Orchestrator Open

**Orquestração de tarefas e acompanhamento de equipes de IA, com servidor Node/Express e interface React.** Edição pública de desenvolvimento e auto-hospedagem da [LOFRANO TECNOLOGIA](https://lofranotecnologia.com.br).

[Veja como o projeto organiza tarefas e agentes na LOFRANO Tecnologia](https://lofranotecnologia.com.br/projetos/nexus-orchestrator/)

O projeto reúne tarefas, salas, filas e integrações opcionais com executores. A interface de escritório permite visualizar o trabalho; um modo separado acompanha uma frota externa apenas para leitura. A existência de um agente na tela não comprova que um modelo foi chamado ou que uma entrega foi publicada.

## Escolha como usar

| Modo | Processo | Finalidade |
| --- | --- | --- |
| Aplicação local | `server/index.js` | Trabalhar com a aplicação e configurar integrações opcionais em ambiente próprio. |
| Observador de equipe externa | `server/fleetServer.js` | Exibir um snapshot produzido por outro controlador, sem executar modelos ou comandos. |

Os dois servidores usam a porta **4000** por padrão. Execute somente um deles nessa porta. Este repositório não provisiona contas de provedores nem inclui a operação privada, dados ou implantação hospedada da LOFRANO.

## Instalar e iniciar a aplicação local

Requisitos: **Node.js 22.12 ou superior**, npm e Git. Os comandos abaixo usam um shell compatível com POSIX. As dependências de servidor e interface são separadas; não há um `package.json` na raiz.

```sh
git clone https://github.com/martinlofranodeoliveira/NexusOrchestrator-open.git
cd NexusOrchestrator-open
npm --prefix server ci
npm --prefix web-v2 ci
cp -n .env.example .env
npm --prefix web-v2 run build
node server/index.js
```

Abra <http://127.0.0.1:4000/>. Antes de iniciar, revise sua configuração local e escolha uma pasta de trabalho própria. Configure somente os provedores e integrações que pretende usar. Chamadas a serviços externos podem consumir recursos ou créditos quando acionadas pelo operador.

Despacho automático, retomada de órfãos e criação de tarefas demonstrativas ficam **desativados por padrão** e exigem configuração explícita. Usar o servidor normal não transforma automaticamente o computador em uma equipe autônoma configurada.

Para desenvolver a interface com recarga local, use `npm --prefix web-v2 run dev` em outro terminal; mantenha o servidor normal separado e consulte o endereço informado pelo Vite.

## Observar uma equipe externa

Depois de instalar as dependências e construir a interface, inicie **somente** este servidor:

```sh
NEXUS_FLEET_SNAPSHOT=/caminho/absoluto/privado/snapshot.json node server/fleetServer.js
```

O modo observador:

- Lê o snapshot indicado pelo operador e atualiza a interface por Socket.IO.
- Não carrega o arquivo de ambiente, não importa o motor normal e não chama provedores.
- Não permite criar tarefas/agentes ou enviar comandos pela interface.
- Exige Host/Origin de loopback; não confirma atividade se o snapshot estiver inválido, indisponível ou sem atualização há mais de 30 segundos.

O controlador externo continua responsável por planejar, executar, validar e publicar. Os POSTs internos do transporte Socket.IO não concedem autoridade para executar ações. Veja o [contrato de snapshot](docs/EXTERNAL_FLEET.md) e o [guia da interface observadora](docs/FLEET_UI.md).

## Componentes e documentação

| Caminho | Conteúdo |
| --- | --- |
| [`server/`](server/) | API, serviços, testes e motor da aplicação local. |
| [`web-v2/`](web-v2/) | Interface React/TypeScript, testes e build Vite. |
| [`docs/AGENT_COLLABORATION.md`](docs/AGENT_COLLABORATION.md) | Registro de capacidades, pedidos de ajuda e limites de um módulo de coordenação; sua integração ainda requer adaptador confiável. |
| [`docs/LANE_CANCELLATION.md`](docs/LANE_CANCELLATION.md) | Comportamento e limites do cancelamento de uma lane. |
| [`lab_tests/`](lab_tests/) | Regressões complementares e testes de módulos reutilizáveis. |
| [`scripts/`](scripts/) | Helpers de validação com ambiente isolado. |

Os módulos em `community/` são auxiliares independentes, em geral funções determinísticas sobre dados sintéticos. Seus testes não comprovam integração na interface, execução de agentes, disponibilidade de provedores ou operação em produção. Consulte o código e o teste do módulo antes de adotá-lo.

### Referência histórica preservada

A [documentação anterior completa](docs/README-HISTORICO.md) foi preservada **byte a byte** a partir do commit `ffcd36d588592d72fc2b022481e9e9c392ab7cf1`. Ela reúne os contratos, exemplos e registros técnicos disponíveis naquele snapshot.

**Os links relativos desse documento histórico foram escritos para a raiz do repositório.** Abra seus caminhos a partir da raiz; eles não foram reescritos para manter o snapshot intacto. As instruções de entrada nesta página e os guias atuais de `docs/` são os pontos de partida. A referência histórica não é um resultado de testes atualizado nem uma garantia de integração de todos os auxiliares.

## Verificar a sua instalação

Com as dependências instaladas em ambiente de desenvolvimento:

```sh
npm --prefix server test
npm --prefix web-v2 test
npm --prefix web-v2 run lint
npm --prefix web-v2 run build
```

Os workflows de [testes gerais](.github/workflows/tests.yml), [observador](.github/workflows/fleet-tests.yml) e [coordenação](.github/workflows/collaboration-tests.yml) registram a validação de cada commit. Os helpers `scripts/checks-offline.py` e `scripts/check-fleet-offline.py` usam fontes/dependências somente leitura e ambiente sem credenciais; dependências são preparadas antes de entrar no sandbox. Consulte os parâmetros dos scripts e os workflows para reproduzir a configuração.

Esta reorganização documental não executa provedores, instala integrações ou certifica plataformas, serviços externos e uso autônomo. Um teste puro de descritor não equivale a um teste de uma equipe real.

## Contribuir

Abra uma issue com objetivo, comportamento observado, versão e exemplo mínimo sintético. Para código, inclua testes relevantes, reprodução e documentação. Prefira uma melhoria útil e completa a alterações feitas apenas para gerar atividade.

Não publique credenciais, arquivos de ambiente reais, bancos, uploads ou dados pessoais em commits, issues, capturas ou pull requests. Exemplos devem usar dados fictícios. Não exponha este ambiente de desenvolvimento à internet sem avaliar autenticação, permissões e implantação.

## Licença e atribuições

O código de titularidade autorizada é distribuído sob [MIT](LICENSE). A declaração **ISC do servidor** e suas condições são preservadas em [LICENSES/ISC-server.txt](LICENSES/ISC-server.txt). O frontend e recursos derivados de **Pixel Agents** mantêm a licença e os créditos; sprites baseados em **MetroCity** mantêm a atribuição CC0 do autor.

Consulte [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) e [LICENSES/](LICENSES/) antes de redistribuir. O nome técnico e a URL existentes são mantidos para preservar imports, links e automações.


<!-- community-core:lane-recovery-steps-size-descriptor -->
### Lane Recovery Steps Size Descriptor for Plan Review

Provides a small deterministic helper to summarize synthetic lane recovery plan sizes from OperationsLaneRecord recovery steps stubs, letting the open orchestration edition report plan verbosity consistently without reading step text, contacting backends, executing models or dispatching agents. It complements existing lane recovery progress, command recovery and escalation descriptors with literal array-length summation and min/max/average only and makes no inference about progress, causes or next steps. This module is independently tested; application and UI integration is outside this change.

Reusable deterministic JSON core: `web-v2/src/community/lane_recovery_steps_size_descriptor.mjs`, API `runFeature(payload)`. This module is independently tested; application/UI integration is outside this change.

Export pure function runFeature(payload) with no I/O, env, processes, time, randomness, callbacks, imports, classes, async, this, reflection, mutable module variables or dependencies. Date is unavailable and must not be used. Input must be a plain object with lanes array of synthetic stubs {steps}; extra properties on payload and on entries are ignored and input is never mutated. Each steps must be an array length 0..50 of strings each length 1..128 with valid Unicode without unpaired surrogates and no C0 control characters except LF/CR/TAB. Any null payload, array payload, non-plain-object payload, missing lanes, non-array lanes, length greater than 1000, non-plain-object entry, missing steps, non-array steps, steps length greater than 50, or missing/non-string/out-of-range/ill-formed step throws TypeError('INVALID_LANE_RECOVERY_STEPS_INPUT') without echoing input. On valid synthetic input return a fresh object with totalLanes, totalSteps, lanesWithSteps, lanesEmpty, maxSteps, minSteps, averageSteps, hasSteps, isEmpty where totalLanes is lanes length, totalSteps is sum of steps lengths, lanesWithSteps counts entries with steps length greater than zero, lanesEmpty is totalLanes minus lanesWithSteps, maxSteps is maximum steps length or zero when empty, minSteps is minimum steps length or zero when empty, averageSteps is totalSteps divided by totalLanes or zero when empty, hasSteps is totalSteps greater than zero, isEmpty is totalSteps strictly equals zero. Build results only with object literals or Object.fromEntries, arrays with push and maps with set where needed, use only for-of and Object.entries or Object.values with Map get or set, allow computed access only for literal nonnegative numeric indices, no dynamic computed access, no reassignment of function or builtin identifiers, no property assignment or update or delete, no Object.assign or create, no aliased builtins or callbacks, no prototype or constructor access. Computation is literal array-length summation and numeric comparison only and makes no inference about tasks, agents, lanes, rooms, providers, progress, health, causes or next steps and never contacts backends or agents. This module is independently tested; application and UI integration is outside this change.

Examples (JSON input and expected output):

```json
{
  "input": {
    "lanes": [
      {
        "steps": [
          "check",
          "retry"
        ]
      },
      {
        "steps": []
      },
      {
        "steps": [
          "escalate"
        ]
      }
    ]
  },
  "output": {
    "averageSteps": 1,
    "hasSteps": true,
    "isEmpty": false,
    "lanesEmpty": 1,
    "lanesWithSteps": 2,
    "maxSteps": 2,
    "minSteps": 0,
    "totalLanes": 3,
    "totalSteps": 3
  }
}
```

```json
{
  "input": {
    "lanes": []
  },
  "output": {
    "averageSteps": 0,
    "hasSteps": false,
    "isEmpty": true,
    "lanesEmpty": 0,
    "lanesWithSteps": 0,
    "maxSteps": 0,
    "minSteps": 0,
    "totalLanes": 0,
    "totalSteps": 0
  }
}
```

```json
{
  "input": {
    "lanes": [
      {
        "steps": [
          "a",
          "b",
          "c"
        ]
      }
    ]
  },
  "output": {
    "averageSteps": 3,
    "hasSteps": true,
    "isEmpty": false,
    "lanesEmpty": 0,
    "lanesWithSteps": 1,
    "maxSteps": 3,
    "minSteps": 3,
    "totalLanes": 1,
    "totalSteps": 3
  }
}
```

Public regression tests: `lab_tests/community_lane_recovery_steps_size_descriptor.test.mjs`.


<!-- community-core:attention-execution-exclusivity-descriptor -->
### Attention Execution Exclusivity Descriptor for Contract Review

Provides a small deterministic helper to summarize synthetic attention task execution flag exclusivity from OperationsAttentionTask execution stubs, letting the open orchestration edition report clean versus idle versus conflicting running/preparing/queued combinations consistently without reading titles, contacting backends, executing models or dispatching agents. It complements existing attention queue-depth, waiting-share, severity and execution-activity descriptors with literal boolean counting only and makes no inference about health, causes or next steps. This module is independently tested; application and UI integration is outside this change.

Reusable deterministic JSON core: `web-v2/src/community/attention_execution_exclusivity_descriptor.mjs`, API `runFeature(payload)`. This module is independently tested; application/UI integration is outside this change.

Export pure function runFeature(payload) with no I/O, env, processes, time, randomness, callbacks, imports, classes, async, this, reflection, mutable module variables or dependencies. Date is unavailable and must not be used. Input must be a plain object with tasks array of synthetic stubs {execution:{running,preparing,queued}}; extra properties on payload, on entries and on execution objects are ignored and input is never mutated. Each execution must be a plain object with running, preparing and queued each strictly boolean. Any null payload, array payload, non-plain-object payload, missing tasks, non-array tasks, length greater than 1000, non-plain-object entry, missing execution, non-plain-object execution, or missing/non-boolean running, preparing or queued throws TypeError('INVALID_ATTENTION_EXECUTION_EXCLUSIVITY_INPUT') without echoing input. On valid synthetic input return a fresh object with totalTasks, cleanCount, idleCount, conflictCount, runningCount, preparingCount, queuedCount, hasConflict, isClean where totalTasks is tasks length, runningCount/preparingCount/queuedCount count entries with that flag strictly true, cleanCount counts entries with exactly one flag true, idleCount counts entries with zero flags true, conflictCount counts entries with more than one flag true, hasConflict is conflictCount greater than zero, isClean is conflictCount strictly equals zero. Build results only with object literals or Object.fromEntries, arrays with push and maps with set where needed, use only for-of and Object.entries or Object.values with Map get or set, allow computed access only for literal nonnegative numeric indices, no dynamic computed access, no reassignment of function or builtin identifiers, no property assignment or update or delete, no Object.assign or create, no aliased builtins or callbacks, no prototype or constructor access. Computation is literal boolean counting and numeric comparison only and makes no inference about tasks, agents, lanes, rooms, providers, progress, health, causes or next steps and never contacts backends or agents. This module is independently tested; application and UI integration is outside this change.

Examples (JSON input and expected output):

```json
{
  "input": {
    "tasks": [
      {
        "execution": {
          "preparing": false,
          "queued": false,
          "running": true
        }
      },
      {
        "execution": {
          "preparing": false,
          "queued": false,
          "running": false
        }
      },
      {
        "execution": {
          "preparing": false,
          "queued": true,
          "running": true
        }
      }
    ]
  },
  "output": {
    "cleanCount": 1,
    "conflictCount": 1,
    "hasConflict": true,
    "idleCount": 1,
    "isClean": false,
    "preparingCount": 0,
    "queuedCount": 1,
    "runningCount": 2,
    "totalTasks": 3
  }
}
```

```json
{
  "input": {
    "tasks": []
  },
  "output": {
    "cleanCount": 0,
    "conflictCount": 0,
    "hasConflict": false,
    "idleCount": 0,
    "isClean": true,
    "preparingCount": 0,
    "queuedCount": 0,
    "runningCount": 0,
    "totalTasks": 0
  }
}
```

```json
{
  "input": {
    "tasks": [
      {
        "execution": {
          "preparing": true,
          "queued": false,
          "running": false
        }
      },
      {
        "execution": {
          "preparing": false,
          "queued": true,
          "running": false
        }
      }
    ]
  },
  "output": {
    "cleanCount": 2,
    "conflictCount": 0,
    "hasConflict": false,
    "idleCount": 0,
    "isClean": true,
    "preparingCount": 1,
    "queuedCount": 1,
    "runningCount": 0,
    "totalTasks": 2
  }
}
```

Public regression tests: `lab_tests/community_attention_execution_exclusivity_descriptor.test.mjs`.


<!-- community-core:room-floor-occupancy-descriptor -->
### Room Floor Occupancy Descriptor for Capacity Review

Provides a small deterministic helper to aggregate synthetic room floor load from OperationsRoomSummary floor and occupants stubs, letting the open orchestration edition report per-floor occupancy consistently without reading names, teams or descriptions, contacting backends, executing models or dispatching agents. It complements existing room floor, floor-spread, occupancy and capacity-load descriptors with literal group-by-floor summation and min/max/average only and makes no inference about progress, causes or next steps. This module is independently tested; application and UI integration is outside this change.

Reusable deterministic JSON core: `web-v2/src/community/room_floor_occupancy_descriptor.mjs`, API `runFeature(payload)`. This module is independently tested; application/UI integration is outside this change.

Export pure function runFeature(payload) with no I/O, env, processes, time, randomness, callbacks, imports, classes, async, this, reflection, mutable module variables or dependencies. Date is unavailable and must not be used. Input must be a plain object with rooms array of synthetic stubs {floor, occupants}; extra properties on payload and on entries are ignored and input is never mutated. Each floor must be an integer 0..200. Each occupants must be an integer 0..100000. Any null payload, array payload, non-plain-object payload, missing rooms, non-array rooms, length greater than 1000, non-plain-object entry, missing floor, non-integer/out-of-range floor, missing occupants, non-integer/out-of-range occupants throws TypeError('INVALID_ROOM_FLOOR_OCCUPANCY_INPUT') without echoing input. On valid synthetic input return a fresh object with totalRooms, distinctFloors, totalOccupants, maxFloorOccupants, minFloorOccupants, averageFloorOccupants, busiestFloor, quietestFloor, hasOccupants, isEmpty where totalRooms is rooms length, distinctFloors is number of distinct floor values, totalOccupants is sum of occupants, maxFloorOccupants is maximum per-floor summed occupants or zero when empty, minFloorOccupants is minimum per-floor summed occupants or zero when empty, averageFloorOccupants is totalOccupants divided by distinctFloors or zero when empty, busiestFloor is floor with maximum summed occupants with lowest floor on ties or null when empty, quietestFloor is floor with minimum summed occupants with lowest floor on ties or null when empty, hasOccupants is totalOccupants greater than zero, isEmpty is totalOccupants strictly equals zero. Build results only with object literals or Object.fromEntries, arrays with push and maps with set where needed, use only for-of and Object.entries or Object.values with Map get or set, allow computed access only for literal nonnegative numeric indices, no dynamic computed access, no reassignment of function or builtin identifiers, no property assignment or update or delete, no Object.assign or create, no aliased builtins or callbacks, no prototype or constructor access. Computation is literal integer grouping, summation and numeric comparison only and makes no inference about tasks, agents, lanes, rooms, providers, progress, health, causes or next steps and never contacts backends or agents. This module is independently tested; application and UI integration is outside this change.

Examples (JSON input and expected output):

```json
{
  "input": {
    "rooms": [
      {
        "floor": 0,
        "occupants": 2
      },
      {
        "floor": 1,
        "occupants": 3
      },
      {
        "floor": 0,
        "occupants": 1
      }
    ]
  },
  "output": {
    "averageFloorOccupants": 3,
    "busiestFloor": 0,
    "distinctFloors": 2,
    "hasOccupants": true,
    "isEmpty": false,
    "maxFloorOccupants": 3,
    "minFloorOccupants": 3,
    "quietestFloor": 0,
    "totalOccupants": 6,
    "totalRooms": 3
  }
}
```

```json
{
  "input": {
    "rooms": []
  },
  "output": {
    "averageFloorOccupants": 0,
    "busiestFloor": null,
    "distinctFloors": 0,
    "hasOccupants": false,
    "isEmpty": true,
    "maxFloorOccupants": 0,
    "minFloorOccupants": 0,
    "quietestFloor": null,
    "totalOccupants": 0,
    "totalRooms": 0
  }
}
```

```json
{
  "input": {
    "rooms": [
      {
        "floor": 2,
        "occupants": 0
      },
      {
        "floor": 2,
        "occupants": 5
      },
      {
        "floor": 3,
        "occupants": 1
      }
    ]
  },
  "output": {
    "averageFloorOccupants": 3,
    "busiestFloor": 2,
    "distinctFloors": 2,
    "hasOccupants": true,
    "isEmpty": false,
    "maxFloorOccupants": 5,
    "minFloorOccupants": 1,
    "quietestFloor": 3,
    "totalOccupants": 6,
    "totalRooms": 3
  }
}
```

Public regression tests: `lab_tests/community_room_floor_occupancy_descriptor.test.mjs`.


<!-- community-core:lane-packet-requester-descriptor -->
### Lane Packet Requester Descriptor for Coordination Review

Provides a small deterministic helper to summarize synthetic lane collaboration packet requester attachment from OperationsLaneRecord packet/requestedBy stubs, letting the open orchestration edition report packet-bearing versus bare lanes and requested versus unrequested packets consistently without reading phase, scope or requester identities, contacting backends, executing models or dispatching agents. It complements existing lane failure-presence, retry, load, event and recovery descriptors with literal null-versus-plain-object counting only and makes no inference about progress, health, causes or next steps. This module is independently tested; application and UI integration is outside this change.

Reusable deterministic JSON core: `web-v2/src/community/lane_packet_requester_descriptor.mjs`, API `runFeature(payload)`. This module is independently tested; application/UI integration is outside this change.

Export pure function runFeature(payload) with no I/O, env, processes, time, randomness, callbacks, imports, classes, async, this, reflection, mutable module variables or dependencies. Date is unavailable and must not be used. Input must be a plain object with lanes array of synthetic stubs {packet}; extra properties on payload, on entries, on packet objects and on requestedBy objects are ignored and input is never mutated. Each entry must be a plain object with packet present; each packet must be null or a plain object; when packet is a plain object it must have requestedBy present which must be null or a plain object. Any null payload, array payload, non-plain-object payload, missing lanes, non-array lanes, length greater than 1000, non-plain-object entry, missing packet, non-null-non-plain-object packet, missing requestedBy on packet objects, or non-null-non-plain-object requestedBy throws TypeError('INVALID_LANE_PACKET_REQUESTER_INPUT') without echoing input. On valid synthetic input return a fresh object with totalLanes, withPacket, withoutPacket, withRequester, packetWithoutRequester, hasPacket, hasRequester, isBare where totalLanes is lanes length, withPacket counts entries with packet as plain object, withoutPacket is totalLanes minus withPacket, withRequester counts entries with packet as plain object and requestedBy as plain object, packetWithoutRequester is withPacket minus withRequester, hasPacket is withPacket greater than zero, hasRequester is withRequester greater than zero, isBare is withPacket strictly equals zero. Build results only with object literals or Object.fromEntries, arrays with push and maps with set where needed, use only for-of and Object.entries or Object.values with Map get or set, allow computed access only for literal nonnegative numeric indices, no dynamic computed access, no reassignment of function or builtin identifiers, no property assignment or update or delete, no Object.assign or create, no aliased builtins or callbacks, no prototype or constructor access. Computation is literal null-versus-plain-object presence counting with subtraction and comparison only and makes no inference about tasks, agents, lanes, rooms, providers, progress, health, causes or next steps and never contacts backends or agents. This module is independently tested; application and UI integration is outside this change.

Examples (JSON input and expected output):

```json
{
  "input": {
    "lanes": [
      {
        "packet": null
      },
      {
        "packet": {
          "requestedBy": null
        }
      },
      {
        "packet": {
          "requestedBy": {
            "id": "u1",
            "name": "Ada"
          }
        }
      }
    ]
  },
  "output": {
    "hasPacket": true,
    "hasRequester": true,
    "isBare": false,
    "packetWithoutRequester": 1,
    "totalLanes": 3,
    "withPacket": 2,
    "withRequester": 1,
    "withoutPacket": 1
  }
}
```

```json
{
  "input": {
    "lanes": []
  },
  "output": {
    "hasPacket": false,
    "hasRequester": false,
    "isBare": true,
    "packetWithoutRequester": 0,
    "totalLanes": 0,
    "withPacket": 0,
    "withRequester": 0,
    "withoutPacket": 0
  }
}
```

```json
{
  "input": {
    "lanes": [
      {
        "note": "x",
        "packet": {
          "phase": "review",
          "requestedBy": {
            "id": "u9",
            "name": "Bo"
          }
        }
      }
    ]
  },
  "output": {
    "hasPacket": true,
    "hasRequester": true,
    "isBare": false,
    "packetWithoutRequester": 0,
    "totalLanes": 1,
    "withPacket": 1,
    "withRequester": 1,
    "withoutPacket": 0
  }
}
```

Public regression tests: `lab_tests/community_lane_packet_requester_descriptor.test.mjs`.


<!-- community-core:lane-failure-consistency-descriptor -->
### Lane Failure Consistency Descriptor for Review

Provides a small deterministic helper to summarize synthetic lane failure-class agreement across OperationsLaneRecord lane, recovery and event layers, letting the open orchestration edition report clean versus consistently classified versus mismatched lanes consistently without reading messages, contacting backends, executing models or dispatching agents. It complements existing lane failure-presence, event failure-count, retry, load, packet-requester and recovery descriptors with literal null-versus-string collection and string-equality distinct-value counting only and makes no inference about progress, health, causes or next steps. This module is independently tested; application and UI integration is outside this change.

Reusable deterministic JSON core: `web-v2/src/community/lane_failure_consistency_descriptor.mjs`, API `runFeature(payload)`. This module is independently tested; application/UI integration is outside this change.

Export pure function runFeature(payload) with no I/O, env, processes, time, randomness, callbacks, imports, classes, async, this, reflection, mutable module variables or dependencies. Date is unavailable and must not be used. Input must be a plain object with lanes array of synthetic stubs with failureClass, recoveryFailureClass and eventFailureClasses; extra properties on payload and on entries are ignored and input is never mutated. Each failureClass and each recoveryFailureClass must be null or a string length 1..128 with valid Unicode without unpaired surrogates and no C0 control characters except LF/CR/TAB. Each eventFailureClasses must be an array length 0..50 where each item is null or a string length 1..128 with valid Unicode without unpaired surrogates and no C0 control characters except LF/CR/TAB. Any null payload, array payload, non-plain-object payload, missing lanes, non-array lanes, length greater than 1000, non-plain-object entry, missing failureClass, missing recoveryFailureClass, missing eventFailureClasses, non-array eventFailureClasses, eventFailureClasses length greater than 50, or missing or non-null-non-string or out-of-range or ill-formed failureClass, recoveryFailureClass or event item throws TypeError('INVALID_LANE_FAILURE_CONSISTENCY_INPUT') without echoing input. On valid synthetic input return a fresh object with totalLanes, cleanLanes, consistentLanes, mismatchedLanes, hasFailure, hasMismatch, isClean and isConsistent where totalLanes is lanes length, cleanLanes counts entries with zero non-null failure strings across failureClass, recoveryFailureClass and eventFailureClasses, consistentLanes counts entries with at least one string and all strings strictly equal, mismatchedLanes is totalLanes minus cleanLanes minus consistentLanes, hasFailure is cleanLanes less than totalLanes, hasMismatch is mismatchedLanes greater than zero, isClean is cleanLanes strictly equals totalLanes, isConsistent is mismatchedLanes strictly equals zero. Build results only with object literals or Object.fromEntries, arrays with push and maps with set where needed, use only for-of and Object.entries or Object.values with Map get or set, allow computed access only for literal nonnegative numeric indices, no dynamic computed access, no reassignment of function or builtin identifiers, no property assignment or update or delete, no Object.assign or create, no aliased builtins or callbacks, no prototype or constructor access. Computation is literal null collection and strict string-equality distinct-value counting only and makes no inference about tasks, agents, lanes, rooms, providers, progress, health, causes or next steps and never contacts backends or agents. This module is independently tested; application and UI integration is outside this change.

Examples (JSON input and expected output):

```json
{
  "input": {
    "lanes": [
      {
        "eventFailureClasses": [
          "timeout",
          null
        ],
        "failureClass": "timeout",
        "recoveryFailureClass": "timeout"
      },
      {
        "eventFailureClasses": [],
        "failureClass": null,
        "recoveryFailureClass": null
      },
      {
        "eventFailureClasses": [
          null
        ],
        "failureClass": "timeout",
        "recoveryFailureClass": "auth"
      }
    ]
  },
  "output": {
    "cleanLanes": 1,
    "consistentLanes": 1,
    "hasFailure": true,
    "hasMismatch": true,
    "isClean": false,
    "isConsistent": false,
    "mismatchedLanes": 1,
    "totalLanes": 3
  }
}
```

```json
{
  "input": {
    "lanes": []
  },
  "output": {
    "cleanLanes": 0,
    "consistentLanes": 0,
    "hasFailure": false,
    "hasMismatch": false,
    "isClean": true,
    "isConsistent": true,
    "mismatchedLanes": 0,
    "totalLanes": 0
  }
}
```

```json
{
  "input": {
    "lanes": [
      {
        "eventFailureClasses": [
          null,
          "io"
        ],
        "failureClass": null,
        "recoveryFailureClass": "io"
      }
    ]
  },
  "output": {
    "cleanLanes": 0,
    "consistentLanes": 1,
    "hasFailure": true,
    "hasMismatch": false,
    "isClean": false,
    "isConsistent": true,
    "mismatchedLanes": 0,
    "totalLanes": 1
  }
}
```

Public regression tests: `lab_tests/community_lane_failure_consistency_descriptor.test.mjs`.


<!-- community-core:attention-title-accessibility-descriptor -->
### Attention Title Accessibility Descriptor for Content Review

Provides a small deterministic helper to summarize synthetic attention task title label accessibility from OperationsAttentionTask title stubs, letting the open orchestration edition report blank versus labeled titles consistently without reading status or severity, contacting backends, executing models or dispatching agents. It complements existing attention assignment-gap, severity, queue-depth, waiting-share and execution descriptors with literal empty-or-whitespace-only detection only and makes no inference about health, causes or next steps. This module is independently tested; application and UI integration is outside this change.

Reusable deterministic JSON core: `web-v2/src/community/attention_title_accessibility_descriptor.mjs`, API `runFeature(payload)`. This module is independently tested; application/UI integration is outside this change.

Export pure function runFeature(payload) with no I/O, env, processes, time, randomness, callbacks, imports, classes, async, this, reflection, mutable module variables or dependencies. Date is unavailable and must not be used. Input must be a plain object with tasks array of synthetic stubs {title}; extra properties on payload and on entries are ignored and input is never mutated. Each title must be a string length 0..128 with valid Unicode without unpaired surrogates and no C0 control characters except LF/CR/TAB. Any null payload, array payload, non-plain-object payload, missing tasks, non-array tasks, length greater than 1000, non-plain-object entry, missing title, or non-string/out-of-range/ill-formed title throws TypeError('INVALID_ATTENTION_TITLE_ACCESSIBILITY_INPUT') without echoing input. On valid synthetic input return a fresh object with totalTasks, labeledCount, blankCount, hasBlank, isAccessible where totalTasks is tasks length, blankCount counts entries with title empty or containing only space/TAB/LF/CR, labeledCount is totalTasks minus blankCount, hasBlank is blankCount greater than zero, isAccessible is blankCount strictly equals zero. Build results only with object literals or Object.fromEntries, arrays with push and maps with set where needed, use only for-of and Object.entries or Object.values with Map get or set, allow computed access only for literal nonnegative numeric indices, no dynamic computed access, no reassignment of function or builtin identifiers, no property assignment or update or delete, no Object.assign or create, no aliased builtins or callbacks, no prototype or constructor access. Computation is literal empty-or-whitespace-only title detection and numeric comparison only and makes no inference about tasks, agents, lanes, rooms, providers, progress, health, causes or next steps and never contacts backends or agents. This module is independently tested; application and UI integration is outside this change.

Examples (JSON input and expected output):

```json
{
  "input": {
    "tasks": [
      {
        "title": "Review lane"
      },
      {
        "title": ""
      },
      {
        "title": "   "
      }
    ]
  },
  "output": {
    "blankCount": 2,
    "hasBlank": true,
    "isAccessible": false,
    "labeledCount": 1,
    "totalTasks": 3
  }
}
```

```json
{
  "input": {
    "tasks": []
  },
  "output": {
    "blankCount": 0,
    "hasBlank": false,
    "isAccessible": true,
    "labeledCount": 0,
    "totalTasks": 0
  }
}
```

```json
{
  "input": {
    "tasks": [
      {
        "title": "Triage"
      },
      {
        "title": "Escalate\nReview"
      }
    ]
  },
  "output": {
    "blankCount": 0,
    "hasBlank": false,
    "isAccessible": true,
    "labeledCount": 2,
    "totalTasks": 2
  }
}
```

Public regression tests: `lab_tests/community_attention_title_accessibility_descriptor.test.mjs`.
