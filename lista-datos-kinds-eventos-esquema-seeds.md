# Datos y kinds a medio construir — agente main 6448c89
Solo lectura. Fly/Doppler = resto/plan, no producción; todo corre en el
ordenador de Alfonso, flags locales no verificables desde el repo.

## Conteos
- Kinds records: 392 = 165 sanos + 174 escrito-sin-lector + 50 leído-sin-escritor + 3 declarados sin uso. Huérfanos 227/392 (58%).
- Eventos: 192 declarados = 60 emitidos (33 con consumidor, 27 sin) + 132 sin emitir (69%).
- Tablas: 38 creadas en código + 2 esperadas no creadas. Índices no-PK: 27, 17 con consulta, 10 decorativos/semi.
- Patrón central: 31 workspaces escriben 156 kinds de comando que ninguna query lee y 25 queries leen ws-*-all que nadie escribe; handlers nunca se ejecutan (dispatcher no llama, BINDINGS=[]).

## Kinds escrito-sin-lector (fuera de ws)
alert-fire-state, auth-provider-index, bus-audit-observations,
capability-bundle-revisions, capability-declarations, view-declarations,
cognitive-turn-thought-indexes, failure-lessons (TTL180d),
kernel-promotion-receipts, learning-confirmed-successes,
learning-observations, learning-patterns (TTL180d),
observer-egress-admission, pattern-candidate-links, reaction-deliveries,
resend-delivery-event, runtime-checkpoints, verifier-fewshots.
Archivos: alerts/service.ts, users.ts, events/consumers/audit.ts,
company-routes.ts, build-applier.ts, kernel/graph/store-store.ts,
learning/observer.ts, service.ts, observer/egress-policy.ts,
execution/pattern-drafts.ts, reactions/engine.ts, resend-delivery.ts,
agents/runtime.ts, verification/llm-verifier.ts.

## Kinds ws comando sin lector (156)
Patrón ws-<módulo>-<acción> en packages/workspaces/<módulo>/src/application/commands.ts,
solo get de deduplicación. Módulos: 02-whatsapp(5), 03-hubspot(8),
04-holded(7), 05-google-drive(5), 06-google-calendar(6), 08-chatgpt(4),
09-airtable(6), 10-perdoo(4), 11-holded-tesoreria(6), 12-odoo-purchase(4),
13-productive(4), 14-zendesk(5), 15-docusign(5), 16-n8n(5),
17-process-street(5), 18-factorial(5), 19-personio(4), 20-ramp(5),
21-stripe(3: disputes/refunds/subscriptions), 22-canva(4), 23-buffer(4),
24-shopify(4), 25-intercom(4), 26-odoo-inventory(6),
27-maintainx(5), 28-odoo-manufacturing(5), 29-isms-online(6),
30-microsoft-entra(5), 31-suitedash(5), 32-notion(5), 33-langsmith(5).

## Kinds leído-sin-escritor (50)
actor-organizations, actor-publications*, audit-migration,
authority-rules, build-specs, company-method-heads,
company-method-revisions, domain-publications, domain-revisions,
family-member, gmb-connection, ontology-approval-revocations,
persona-instances*, procedures, professional-days*,
professional-sprints*, reaction-rules, redes-approved-projections,
social-connections, stripe-customer-bindings, triggers, y 25 ws-*-all
(buffer, canva, docusign, factorial, google-calendar, google-drive,
intercom, isms-online, langsmith, maintainx, microsoft-entra, n8n,
notion, odoo-inventory, odoo-manufacturing, odoo-purchase, perdoo,
personio, process-street, productive, ramp, shopify, suitedash,
whatsapp, zendesk) + ws-gmail-labels, ws-linear-projects,
ws-stripe-revenue, ws-trello-columns. (*posible siembra por scripts)
Lectores: cognition/v2/graph.ts, kernel/audit/store-store.ts,
authority/adapters.ts, build-applier.ts, observation/snapshots.ts,
capabilities/domain-publication.ts, gift.ts, gmb-routes.ts,
chromatic/card-ontology.ts, personas-bootstrap.ts, professional-routes.ts,
reactions/engine.ts, redes-package.ts, social-routes.ts, billing-routes.ts,
packages/workspaces/*/queries.ts.

## Declarados sin uso
day-plans (solo índice db.ts), google-credentials y action-receipts
(solo clasificados engine/tenant-records.ts).

## Eventos sin emitir (132)
124 de workspaces: handlers nunca ejecutados
(engine/workspaces/dispatcher.ts:47, governed-command-map.ts BINDINGS=[]).
Por módulo en packages/workspaces/<módulo>/src/events/published.ts:
01-gmail email.received/sent/thread.linked/label.applied;
02-whatsapp message.received/sent/identity.linked;
03-hubspot lead.created, opportunity.created/stage.changed, sales.activity.logged;
04-holded invoice.drafted/issued/paid/voided, expense.recorded;
05-drive document.uploaded/classified/linked/archived;
06-calendar event.created/rescheduled/cancelled;
07-linear workitem.created/assigned/completed/blocked;
08-chatgpt assistant.run.started/completed, tool.invoked;
09-airtable dataset.record.created/updated;
10-perdoo objective.created/closed, keyresult.updated;
11-tesoreria bank.transaction.imported/reconciled, discrepancy.detected;
12-purchase purchase.requested, order.approved/received;
13-productive resource.allocated, time.logged, budget.adjusted;
14-zendesk ticket.created/assigned/resolved/escalated;
15-docusign envelope.prepared/sent/signed/completed;
16-n8n workflow.executed/failed/completed;
17-process-street sop.started/step.completed/completed/aborted;
18-factorial employee.created, leave.approved/rejected, attendance.recorded;
19-personio position.opened, onboarding.started/completed, employment.closed;
20-ramp expense.submitted/approved/rejected/receipt.attached;
21-stripe payment.succeeded/failed, refund.issued, dispute.opened;
22-canva brief.created, design.generated, asset.exported/published;
23-buffer post.composed/scheduled/published/metrics.collected;
24-shopify order.created/fulfilled/returned, inventory.synced;
25-intercom conversation.opened/closed;
26-inventory stock.received/issued/transferred/adjusted/low;
27-maintainx asset.registered, maintenance.opened/completed, inspection.recorded;
28-manufacturing production.planned/started/output.recorded/closed;
29-isms risk.registered, control.assigned, evidence.attached, review.scheduled;
30-entra principal.created, role.assigned, access.revoked, policy.updated;
31-suitedash portal.invited, request.submitted, case.updated, document.shared;
32-notion page.created/updated/archived;
33-langsmith run.recorded, span.recorded, evaluation.submitted;
34-trello board.created, card.created/moved/archived.
Fuera de ws: action.deferred/cancelled remapeados a system.maintenance
(index.ts:179); sop.pattern.activated sin llamante
(execution/pattern-publication.ts:82); ui.representation.published sin
llamante (cognition/v2/representation-publication.ts:140);
verification.executed/disagreement, system.error, message.edited sin
emisor (events/types.ts). Consumidores esperando: kernel MAPPING,
audit consumer, admin-routes cuenta verification.* a cero.

## Eventos emitidos sin consumidor específico (27)
task.created/status_changed/controlled/waiting_input/waiting_approval
(service.ts); sop.step_started/skipped (sop-executor.ts);
action.proposed/approved (actions.ts); monitor.check/failed;
system.startup/maintenance; actor.activation.changed;
policy.evaluated (policy/engine.ts, ruido en cada can());
agent.runtime_spawned/completed/failed; context.assembled;
conversation.routed, transversal.transfer.decided, errand.updated;
build.applied; cognition.card.created/injected; code.run.progress;
kernel.operation.decided (descarta tenantId, owner=kernel).
ReactionEngine subscribeToBus sin llamante: reglas nunca evaluadas
(reactions/engine.ts:148). SSE /api/events/stream sin consumidor web actual.

## Esquema
Sin migraciones versionadas; DDL idempotente disperso (db.ts:756).
Sin COGNITION_V2_TENANTS solo existe records (app.ts:167). Transversal
7 tablas tras flag+tenant+cognition (transversal/compose.ts:42).
Longitudinal tras flag apagado (cognition/v2/runtime.ts:212).
Voz 5 tablas + cyber 2 sin llamante en runtime, solo tests
(voice-v2/coordinator.ts:18, security-v2/event-relay.ts:12).
RLS instaladores solo tests (db-rls.ts:37). tenant_configs/members solo
comentarios (kernel/config/database-resolver.ts). delivery_recoveries
escrita sin lector runtime; consumer_ref escrita nunca seleccionada
(cognition/v2/context.ts:546,626).
Índices decorativos: day_plans_date (kind inexistente), agent_roles_active,
build_status, tasks_role, system_events_source, longitudinal_identity_key
(duplica PK); semi: system_events_type_ts, system_events_idx cola.
pgvector: columna embedding+HNSW solo con DATABASE_URL, nadie la escribe
(embeddings en data JSONB, rag.ts:382) ni la lee (cast desde JSONB,
rag.ts:286): HNSW indexa NULLs. Índice útil solo en comentario
(rag.ts:265). pgvectorReady calculado y no leído. Defecto local PGlite:
fallback JS coseno+BM25 (rag.ts:556).
Scripts migración legacy contradictorios: migrate-tenant-id,
drop-tenant-id-column, migrate-tenant-membership/scope asumen modelo
retirado y tenant default rechazado; siguen en package.json.

## Seeds
seedAgents cero llamantes (service.ts:997). wirePersonaBootstrap cero
llamantes (kernel/personas-bootstrap.ts:21). Maitreya personas no
importadas, signup sops:[], sopIds:[] pese a team.json, 6ª persona nunca
publicada. Agntia historical-*/ana/lucas nunca sembradas. sevende/iadev
solo bootstrap manual. _example y sops-examples sin lector. SOP WhatsApp
solo tests. projectDailyAgenda solo tests. Ontología parseada y descartada
(app.ts:588). 7 scripts seed/provision sin comando package.json. Notebook
64 páginas solo POST manual tenant agntia. communication-cards solo test.
Signup: solo usuario+membership, empresa vacía. Alta admin: solo registro.
Login live: solo identity Laia. Sample defecto: 4 mails, 3 eventos, PDF.
Bootstrap agencia manual sí siembra completo, pero re-bootstrap no
actualiza SOPs/schema/memorias, resetea stats, no siembra agenda.
seed-demo referencias a 7 sopIds nunca sembradas. seed-agency sin tenant.
seed-business-schema ilegible por ruta scoped. profile-facts solo ruta
bundle. hacer-sprint siembra perezosa.
