## VanillaBP Business Cockpit adapter for Operaton

This adapter is what lets the [VanillaBP Business Cockpit](https://github.com/vanillabp/business-cockpit)
show the user tasks and the business cases of an application whose workflows run on
[Operaton](https://operaton.org/). It is a cockpit adapter, not a BPMS adapter: the engine belongs
to the [VanillaBP Operaton adapter](https://github.com/vanillabp/operaton-adapter), and what this
artifact adds is a pair of ears. It runs inside an application on
[VanillaBP](https://www.vanillabp.io) Version 2. It listens to the embedded engine, asks your application what a task or a case is
about, and hands the result to the cockpit server.

Operaton is a fork of Camunda 7, and this adapter is made from the
[cockpit adapter for Camunda 7](https://github.com/vanillabp/business-cockpit-camunda7-adapter/wiki). It
behaves the same way, so the reasons behind it are the decisions of the Camunda 7 adapter, and the
`(why)` links below point there.

Everything which is the same whichever engine you run on belongs to the cockpit itself: the transports
to the cockpit server, the `@UserTaskDetailsProvider` and `@WorkflowDetailsProvider` methods, the
templates the titles are rendered from. It is documented in the
[Business Cockpit wiki](https://github.com/vanillabp/business-cockpit/wiki): the two transports under
[Connecting a workflow module](https://github.com/vanillabp/business-cockpit/wiki/Connecting-a-workflow-module),
the two provider methods under
[Reporting workflows and user tasks](https://github.com/vanillabp/business-cockpit/wiki/Reporting-workflows-and-user-tasks),
and the templates under
[Templates](https://github.com/vanillabp/business-cockpit/wiki/Templates). Read those first. This wiki
adds what a user of the Operaton half has to know:

1. [Getting started](#getting-started)<br>
   The one dependency per platform, and what has to be there already.
1. [Configuration](Configuration)<br>
   Every key the cockpit reads.
1. [What this adapter does to your engine](#what-this-adapter-does-to-your-engine)<br>
   The listeners it installs, why they are built-in, what a report carries, when a called process
   is a case of its own and which version of your model it reports.
1. [Moving from Camunda 7](#moving-from-camunda-7)<br>
   The cockpit while an application moves from Camunda 7 to Operaton.
1. [Supported Operaton version](#supported-operaton-version)<br>
   Which Operaton this adapter is built against, and why it is that one.

## Getting started

Your application already runs on VanillaBP 2 with the Operaton adapter and already has an outbox store,
which on Operaton means a relational database. Everything the cockpit observes is written into that
store first and sent afterwards, so nothing is lost when the cockpit server is down and nothing is
reported for a workflow which was rolled back. The store is the application's own database; an engine
which was given a data source of its own keeps its tables somewhere else, and
[Transactions](#transactions) says what that changes.

Two outbox stores are fine as well. An application which keeps its workflow aggregates in two
persistences configures the cockpit once, and each report is written into the store the transaction of
its own aggregate reaches, which VanillaBP works out from the workflow the event came from.

Import the BOM of your platform (Spring Boot or Quarkus) first, then `io.vanillabp:vanillabp-bom` and
`io.vanillabp.businesscockpit:business-cockpit-bom`, as [Taking versions](https://github.com/vanillabp/adapter-platform-integration/wiki/Platform-integrations#taking-versions-the-platform-bom-first)
in the VanillaBP wiki explains. The cockpit adapter is not part of these BOMs, so its dependency below keeps a
version of its own.

### Spring Boot

One dependency; it pulls in the platform-neutral half of the cockpit adapter:

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>businesscockpit-operaton-adapter-spring-boot</artifactId>
  <version>1.0.0</version>
</dependency>
```

### Quarkus

The same one dependency; it is a Quarkus extension and it brings the neutral half, which is one too:

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>businesscockpit-operaton-adapter-quarkus</artifactId>
  <version>1.0.0</version>
</dependency>
```

Both show the release 1.0.0. Until it is out, take the snapshot of `main`. Its version is the one
in the pom of this repository.

### The smallest configuration which works

Where the cockpit server is, and what the cockpit has to know about your workflow module:

```yaml
vanillabp:
  cockpit:
    rest:
      base-url: http://localhost:8080
  workflow-modules:
    taxi-ride:
      cockpit:
        workflow-module-uri: http://localhost:8081/taxi-ride
        ui-uri-type: WEBPACK_MF_REACT
        ui-uri-path: /remoteEntry.js
        i18n-languages:
          - en
          - de
        bpmn-description-language: en
        initiator-source: by-application
```

Every key is described on the [Configuration](Configuration) page, and a gap in this section ends the
boot with a message naming the key which fills it.

`initiator-source` has no default, and a reporting module without it does not start. Write
`by-application` where your details providers set the initiator themselves, which is the usual case.
Write `system` where this module knows no action a user causes. Nobody can work out later who caused a
case, so a case which ran without an initiator stays without one. Operaton records who started an
instance only if your application set an identity context before it started the workflow. That
recorded user is the only initiator this adapter fills in for you. So with `by-application` your
providers answer for every other report.

Nothing is configured per adapter id. The Operaton half reads what it needs about an engine out of
`vanillabp.adapters.<adapter-id>.*`, which the Operaton adapter already owns, and adds no key of its own. Two
configured Operaton adapter ids are two engines, and both are observed: what the cockpit is told carries
the id of the engine the workflow runs on, which is what keeps a migration between two engines apart.

Which ids those are is VanillaBP's own answer, the same one the Operaton adapter builds its engines
for. So an id which stands only in `prioritized-adapters`, without a section of its own, is observed
like any other, and so is the id an application configuring nothing at all has derived for it.

## What this adapter does to your engine

### The listeners it installs

Your BPMN files are not touched, and neither is the model the engine deploys. On an embedded engine a
listener is not written into a model but attached while the engine parses it, which is what this
adapter does. It adds a listener for `create`, `update`, `complete` and `delete` to every user task of
every process a `@WorkflowService` of your application claims. A process is claimed when a
`@WorkflowService` names it as its `bpmnProcess` or as one of its `secondaryBpmnProcesses`. So a process
which a call activity starts counts too, if a `@WorkflowService` names it as a secondary process.

A user task of such a called process is reported and searched under the business key of its own
process instance. That key has to be the id of your workflow aggregate. Operaton does not pass a
business key to a called process on its own. The Operaton adapter adds
`in businessKey="#{execution.processBusinessKey}"` to a call activity whose called process
shares the aggregate of its caller, in the `operaton` or the `camunda` namespace, whichever your
model uses there. See
[What the adapter changes in the BPMN it deploys](https://github.com/vanillabp/operaton-adapter/wiki#what-the-adapter-changes-in-the-bpmn-it-deploys).
An `in businessKey` you model yourself wins over it, so it has to pass the aggregate's id as
well. Otherwise the cockpit reports none of the tasks of that process, and only a DEBUG line says so.

Any other process gets nothing from this adapter. That is a process your workflow module deploys for
somebody else, which you mark with `implemented-externally: true` at the workflow:

```yaml
vanillabp:
  workflow-modules:
    my-module:
      workflows:
        SomebodyElsesProcess:
          implemented-externally: true
```

It is also a process somebody deployed through the Operaton API, past VanillaBP. Neither of them gets a
listener, and the cockpit hears nothing about them: no task and no case, even when the process
instance carries a business key. Without a `@WorkflowService` there is no workflow aggregate, so there
would be nothing for the cockpit to show. The Camunda 8 and the Process Engine API cockpit adapters do
the same. The rule for a process nobody claims comes from VanillaBP itself and is described under
[a process somebody else serves](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-process-somebody-else-serves).
[(why)](https://github.com/vanillabp/business-cockpit-camunda7-adapter/blob/main/DECISIONS.md#14-only-a-process-a-workflowservice-claims-gets-a-listener-and-is-reported)

They are added as what Operaton calls built-in listeners rather than as listeners of the model, and that
is deliberate. An operator who reassigns or deletes a task from a task list or from the Operaton web
application asks the engine to skip the custom listeners, because those belong to the process and the
operator is stepping outside it. The cockpit is not part of the process, it is the window onto it, so it
still has to hear what happened. A task list showing an assignee nobody can correct is worse than no
task list.
[(why)](https://github.com/vanillabp/business-cockpit-camunda7-adapter/blob/main/DECISIONS.md#1-the-cockpits-task-listeners-are-built-in-and-they-are-added-after-vanillabps)

The listeners run behind the ones VanillaBP attached itself. That matters when a task is completed:
VanillaBP's own listener runs your `@WorkflowTask` method first, and the details provider the cockpit
invokes afterwards is meant to see the workflow aggregate that method changed.

Because the listeners sit on every user task of a claimed process, every such user task appears in the
cockpit, whether or not you wrote a `@UserTaskDetailsProvider` for it. A provider decides how much the
cockpit shows about a task, never whether it shows it at all.
[(why)](https://github.com/vanillabp/business-cockpit-camunda7-adapter/blob/main/DECISIONS.md#2-every-user-task-is-reported-whether-or-not-the-application-enriches-it---a-provider-still-serves-nothing-see-decision-13-and-only-a-claimed-process-counts-see-decision-14)

A provider does not serve a task, though. VanillaBP asks for a `@WorkflowTask` method for every task of
a process your application claims. A user task without one ends the start. If people work the
task off in a task list and no method of yours is meant to run, say so with one line per task:

```yaml
vanillabp:
  workflow-modules:
    my-module:
      workflows:
        MyProcess:
          tasks:
            Approve:
              implemented-externally: true
```

The task is named by its element id or by its form key. The message which ends the start names the
line for each task it misses. The key is explained under
[a task something else serves](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-task-something-else-serves).

### How it learns about workflows

Started, completed and cancelled workflows come from the engine's own history events, through a
handler installed next to the engine's, so history is written exactly as before. No execution listener is
added to any model for this, and a workflow whose end nobody modelled is still reported: a workflow
terminated from the outside never reaches an end event, and Operaton records that as an end carrying a
delete reason, which is what the cockpit shows as cancelled.
[(why)](https://github.com/vanillabp/business-cockpit-camunda7-adapter/blob/main/DECISIONS.md#3-a-workflows-lifecycle-is-read-from-the-engines-history-and-only-for-an-instance-which-is-a-case-of-its-own---a-suspension-is-not-an-update-see-decision-18)

A model which ends a case on its own is not a cancellation. A terminate end event and an interrupting
event subprocess both cut the remaining paths short, and Operaton writes the end they cause without a
delete reason. So the cockpit shows the case as completed. Nothing ended it from the outside. The model
cleaned up and then ran to its own end. Camunda 8 answers the same, so moving an application to the other
engine does not change what the cockpit shows.

A process which a call activity starts is one of two things. It depends on its workflow aggregate:

- **It shares the aggregate of the process which called it.** It is a step of the caller's case. Its start
  and its end are not reported, and its user tasks are reported as tasks of the caller's case.
- **It has a workflow aggregate of its own.** It is a case of its own. VanillaBP starts it as a workflow of
  its own, builds its aggregate with your `@WorkflowStartedByBpms` method and writes the aggregate's id
  into the business key. The cockpit reports its start, its end and its user tasks under the called
  instance. The calling case does not show it, and there is no link between the two cases.

VanillaBP decides which processes share an aggregate, the same way it does when it passes the business
key on: by the `@WorkflowService` classes which declare them. A process which no `@WorkflowService`
declares shares nothing, so a case it calls is a case of its own. The steps of a chain stay with the
highest caller they share the aggregate with.

This is also why the engine has to write history. The cockpit reads what the engine wrote about a
process instance, and every Operaton level from `activity` upwards writes that. The levels above add the
history of tasks, variables and form properties, and the cockpit does not read it. So `none` is the only
one of Operaton's levels the cockpit cannot work with. Operaton's own default is `audit`, so an
application which never touched the level has nothing to do. An application which switched the history
off, through an engine plugin or a customizer of its own, is told so while it boots. Otherwise it would
end up with a cockpit which shows no case at all and says nothing.
[(why)](https://github.com/vanillabp/business-cockpit-camunda7-adapter/blob/main/DECISIONS.md#7-an-engine-writing-none-of-the-process-history-the-cockpit-reads-ends-the-boot)

### Suspended cases and tasks

An operator can suspend a process instance in Operaton, for example in Operaton's Cockpit, through the REST
API or with `RuntimeService.suspendProcessInstanceById`. Its user tasks cannot be worked on until somebody
activates it again. The Business Cockpit shows such a task and such a case as suspended, and both stay in
every list.

Operaton switches the tasks without calling a task listener. The adapter learns about it from the history
event Operaton writes for the instance, the same handler which reports the start and the end. It then
reports every open user task of the instance and, where the instance is a case of its own, the case.
Activating reports the same tasks and the case as active again. The suspension is not reported as a change
of the case as well, so your details provider is not asked.

These ways to suspend are all reported:

- one process instance, or several at once, also as a batch,
- a process definition together with its instances (`includeProcessInstances(true)`),
- a process definition at a later moment, once that moment comes.

A process definition suspended without its instances changes no instance. The running instances go on, so
nothing is reported. An instance which was suspended already when its definition is suspended keeps what
the cockpit shows about its own suspension.

The cockpit also shows who suspended or activated the instance. That is the user signed in to Operaton on
the thread which did it: set by `IdentityService.setAuthenticatedUserId`, or by Operaton's REST API when
it asks for authentication. A batch which runs in the background shows the user who created the batch.
A definition suspended at a later moment shows no person: Operaton's job executor does that work, and
Operaton keeps no user for it.

A process which a call activity started is not suspended together with its caller. Operaton does not do
that, so its tasks can still be worked on, and the cockpit shows them as open. Suspending a step of a case
shows its tasks as suspended, but not the case.

### What runs when

The report is built while the engine's listener runs, and it travels with the outbox entry. The
listener sends nothing, so the engine's transaction never stays open while the adapter waits for a
server:

```mermaid
sequenceDiagram
    participant E as Operaton engine
    participant L as Cockpit listener
    participant A as Your details provider
    participant O as Outbox
    participant D as Outbox dispatcher
    participant C as Cockpit server
    E->>L: user task created (engine transaction)
    L->>A: enrich what the engine said
    A-->>L: details
    L->>O: one entry carrying the report, same transaction
    E-->>O: commit
    D->>C: report, as it was written
```

Everything the cockpit shows comes from the task the engine handed to the listener: the assignee, the
candidates, the due and follow-up dates, the BPMN names, the process version and the variables behind
a `@TaskParam` parameter. So a report says what was true when the event happened, whenever it reaches
the server. A cockpit which is down for ten minutes gets ten-minute-old news rather
than news of the wrong moment.

This is also what a completed task reports. It carries the variables it saw and the candidates it had,
although the engine holds neither once the task is gone.

Repeated changes of one task still collapse into one report. An update which is written while an older
one is still waiting takes its place, so only the youngest state leaves the application.

Your details provider runs in that listener too, in the transaction the engine is in. So a provider
which fails also fails the engine's own work, and the workflow says so. That is on purpose. A report is
only read, but what is read has to be right.

The one thing an event does not say is who started the case. Operaton records that in the history of
the process instance. So a case carries it in the report of its creation, and the cockpit keeps it from
there. This adapter puts no initiator into a user task's report. The report gets the extension's
answer instead: the value your details provider set, or the constant if the module is configured as
`system`. If it is configured as `by-application` and nothing set an initiator, the report fails and
takes the engine's work with it.

Sometimes the engine says nothing about a task or a case, for a workflow module which was never
deployed or an instance without a business key. Then nothing is reported, and the log says which task
or which case it was. A report about something which is still running is dropped in that case. An end is reported anyway, with its
identifiers and without business data, because a completion which never arrives leaves a task the
cockpit shows as open forever. That is logged as well, so the case can be found again.

### Which version it reports

Operaton counts versions per BPMN process id. The first deployment of a model is version 1, and every
deployment of a changed model gets the next number. Every report this adapter writes carries that
number, for a workflow and for a user task.

The number picks your details provider where you wrote more than one of them.
`@UserTaskDetailsProvider(version = "1")` and `@UserTaskDetailsProvider(version = ">1")` serve two
generations of the same task, and `@WorkflowDetailsProvider` takes the same attribute for the case.
VanillaBP compares a range made of numbers with the reported number directly. If a boundary names a
version tag (`operaton:versionTag` or `camunda:versionTag`), it asks the engine which deployment carries that tag.

The cockpit shows the same deployment in another form, written for a person to read. There the tag comes
first and the counted version follows it, so a deployment tagged `release-7` and counted as the fourth
reads `release-7:4`. The plain number picks the method. The string with the tag is what stands next to a
task in the cockpit.

A user task of a called process carries the version of the called process, not the one of its caller.
The task belongs to that model, so its providers are picked by that model's version.

While your application starts, this adapter names every user task of a model it wires to the cockpit.
VanillaBP then checks the providers of each task against the version Operaton gave the model. If a
task has providers and none of them covers that version, the start ends and the message says which
provider to change.

An engine which no longer holds a definition has no version to report. That happens after somebody
deleted a deployment while its history stayed. Such a report carries no version, and then only a
provider which names no version serves it.

### Transactions

The entry is written in the transaction the engine's work happens in, so the cockpit hears about a task
if and only if the workflow which created it was committed. Which transaction that is depends on the
platform rather than on any single key.

On Spring Boot an engine on the application's data source is built with the application's transaction
manager, and the entry goes into the transaction your code is in. An engine which was given
`vanillabp.adapters.<adapter-id>.data-source-name` gets a transaction manager of its own and commits without the
application noticing, so the entry gets a transaction of its own as well. The two then commit
separately, and a crash between them can leave the cockpit showing something the engine rolled back.

On Quarkus the sentence is the same one, and the Operaton adapter is what says it: an engine on a data
source of its own does not join the caller's transaction, so the entry gets a transaction of its own
there as well. Entry and engine work then commit separately, with the same consequence as on Spring
Boot.

XA is not required for any of this. An earlier version of this adapter had the entry ride the engine's
JTA transaction, and that needed `quarkus.datasource.<name>.jdbc.transactions: xa` on every data source
involved, because a second one is enlisted only as an XA resource. The entry enlists nothing of the
engine's any more, so it neither needs the setting nor gains anything from it. Declare your data
sources as XA if something else in your application needs it.

What does buy you one commit for both is giving the engine no database of its own: on one data source
the entry is written in the transaction your code is in, on either platform.
[(why)](https://github.com/vanillabp/business-cockpit-camunda7-adapter/blob/main/DECISIONS.md#5-the-outbox-entry-is-written-in-the-engines-transaction-unless-the-engine-has-its-own---the-quarkus-paragraph-superseded-by-decision-17)

## Moving from Camunda 7

An application moves from Camunda 7 to Operaton in one of the two ways the
[Operaton adapter](https://github.com/vanillabp/operaton-adapter/wiki#migrating-from-camunda-7)
describes. The cockpit follows either of them.

**Side by side.** Both BPMS adapters run in one application, and so do both cockpit adapters: this
one and the [one for Camunda 7](https://github.com/vanillabp/business-cockpit-camunda7-adapter/wiki).
Each listens to its own engine. A user task on Camunda 7 is reported by the Camunda 7 adapter, and a
user task on Operaton by this one. A report carries the adapter id of the engine its workflow runs
on, so the cockpit always asks the adapter of the right engine. Both have different names
everywhere, so they do not get in each other's way.

Camunda 7.24 and Operaton 2.2 bring two versions of the FEEL engine library, and with both on the
classpath the Camunda 7 engine does not start. Exclude `org.camunda.feel:feel-engine` from both
Camunda 7 artifacts, the BPMS adapter and the cockpit adapter, and let the Camunda 7 engine use its
older FEEL implementation:

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>businesscockpit-camunda7-adapter-spring-boot</artifactId>
  <exclusions>
    <exclusion>
      <groupId>org.camunda.feel</groupId>
      <artifactId>feel-engine</artifactId>
    </exclusion>
  </exclusions>
</dependency>
```

The same exclusion goes onto `camunda7-adapter-spring-boot`. The
[README of the Operaton adapter](https://github.com/vanillabp/operaton-adapter#side-by-side) shows
the customizer which switches the older FEEL implementation on.
[(why)](https://github.com/vanillabp/operaton-adapter/blob/main/DECISIONS.md#8-next-to-operaton-22-the-camunda-7-engine-evaluates-decisions-without-the-scala-feel-engine)

**In place.** The application stops on Camunda 7 and starts again on Operaton, on the same database.
Replace the cockpit adapter for Camunda 7 by this one, the same way the BPMS adapter is replaced.
The cockpit adapter keeps nothing in the database, so there is nothing to move.

## Supported Operaton version

This adapter reaches into engine internals, a parse listener and a history event handler. So it uses
exactly the Operaton the [VanillaBP Operaton adapter](https://github.com/vanillabp/operaton-adapter/wiki#supported-operaton-version)
brings, and it names no Operaton version of its own. It was built and tested with the Operaton adapter
2.0, which brings Operaton 2.2. Do not set another Operaton minor in your application.
[(why)](https://github.com/vanillabp/business-cockpit-operaton-adapter/blob/main/DECISIONS.md#2-the-operaton-version-comes-from-the-operaton-adapter-and-there-is-one-line-of-this-extension)
