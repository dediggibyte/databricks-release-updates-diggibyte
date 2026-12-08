Beta

Guardrails are in [Beta](/aws/en/release-notes/release-types). This page explains how to move legacy guardrails to them. Workspace admins can control access to guardrails from the **Previews** page by opting into the **Unity Gateway Service Policies** preview. See  [Manage workspace-level previews](/aws/en/admin/workspace-settings/manage-previews#workspace).

A legacy guardrail is a guardrail that was attached to a single Unity Gateway service before guardrails became Unity Catalog [attribute-based access control (ABAC)](/aws/en/data-governance/unity-catalog/abac/) policies. Legacy guardrails are read-only, but Databricks enforces them. To change one, or to manage it with the REST API, migrate it to a guardrail. You can migrate legacy guardrails with Genie Code, or recreate each one yourself and then delete the legacy guardrail. To move legacy AI Gateway endpoints to Unity Gateway, see [Migrate to Unity Gateway](/aws/en/ai-gateway/migrate-to-unity-gateway).

## How guardrails differ from legacy guardrails

A guardrail is a Unity Catalog policy object, so you manage it like other ABAC policies:

| Feature | Legacy guardrail | Guardrail |
| --- | --- | --- |
| What it is | A setting in the configuration of one service. | A Unity Catalog ABAC policy of type `POLICY_TYPE_SERVICE`. |
| Where it applies | The one service it's attached to. | A catalog, a schema, the metastore, or one service. On a catalog, schema, or metastore, it covers every service of its target type in that scope, including services that you create later. |
| Who it checks | Every caller. | The users, groups, and service principals in **Applied to**, except those in **Except for**. |
| REST API | No published REST API. | The Unity Catalog policies REST API. |
| Limits | Up to 16 on a service. | Up to 100 on a catalog, a schema, or the metastore, and up to 50 ABAC policies on a service. |
| Changes | View and delete only. | Create, view, edit, and delete. |

←✕

| Feature | Legacy guardrail | Guardrail |
| --- | --- | --- |
| What it is | A setting in the configuration of one service. | A Unity Catalog ABAC policy of type `POLICY_TYPE_SERVICE`. |
| Where it applies | The one service it's attached to. | A catalog, a schema, the metastore, or one service. On a catalog, schema, or metastore, it covers every service of its target type in that scope, including services that you create later. |
| Who it checks | Every caller. | The users, groups, and service principals in **Applied to**, except those in **Except for**. |
| REST API | No published REST API. | The Unity Catalog policies REST API. |
| Limits | Up to 16 on a service. | Up to 100 on a catalog, a schema, or the metastore, and up to 50 ABAC policies on a service. |
| Changes | View and delete only. | Create, view, edit, and delete. |

For the full list of guardrail settings, see [Create and manage guardrails](/aws/en/data-governance/unity-catalog/service-policies/manage-guardrails).

## What happens to legacy guardrails

After guardrails become ABAC policies, legacy guardrails work as follows:

* A service's **Policies** tab shows its legacy guardrails with a **Legacy** tag, under a banner that says they're read-only.
* You can view and delete a legacy guardrail, but you can't create or update one.
* Databricks enforces legacy guardrails together with the other guardrails on the service, in one rank order. At the same rank, legacy guardrails run after the others. See [Order of evaluation](/aws/en/data-governance/unity-catalog/service-policies/#order-of-evaluation).
* Legacy guardrails aren't converted automatically. Each one keeps running until you delete it.

## Requirements

* Unity Gateway and the **Unity Gateway Service Policies** preview turned on for your workspace. See [Before you begin](/aws/en/data-governance/unity-catalog/service-policies/#before-you-begin).
* The privileges to create a guardrail on the scope you choose, and to use the function, evaluator model service, or connection that it calls. See [Requirements](/aws/en/data-governance/unity-catalog/service-policies/manage-guardrails#requirements).
* To delete a legacy guardrail: `MANAGE` on the service, plus `USE CATALOG` and `USE SCHEMA` on its parent catalog and schema.
* To migrate with Genie Code: [Genie Code](/aws/en/genie-code/) available in your workspace.

## Plan the migration

A legacy guardrail covers one service. If several services in the same schema or catalog have the same legacy guardrail, you can replace them all with one guardrail on that schema or catalog. That guardrail covers every service of its target type in that scope, including services that you add later. Genie Code creates each replacement on the same service, so to consolidate, [migrate manually](#migrate-manually) and then delete the legacy guardrail on each service.

## Migrate with Genie Code

Genie Code reads a service's legacy guardrails, proposes a guardrail for each one, and makes no change until you confirm. The migrate buttons appear only on services that have legacy guardrails.

1. Open Unity Gateway in your workspace. Select the service on the **Models**, **Providers**, or **MCPs** tab, then click the **Policies** tab.
2. Start the migration:
   * To migrate every legacy guardrail on the service, click **Migrate all guardrails with Genie Code**.
   * To migrate one legacy guardrail, click **Migrate this guardrail** in its row. Or click the guardrail, then click **Migrate this guardrail with Genie Code** in the banner.
3. In the Genie Code panel, review the proposal. For each legacy guardrail, Genie Code proposes a guardrail on the same service, applied to all account users, based on the legacy guardrail's settings and evaluation order. It lists any legacy guardrail that it can't migrate. Check each proposed guardrail against [Settings that change when you migrate](#settings-that-change-when-you-migrate).
4. (Optional) To change a proposed guardrail, for example to apply it to fewer principals, tell Genie Code what to change.
5. Confirm the proposal. Genie Code creates the guardrails, then deletes each legacy guardrail that it replaced. A legacy guardrail that it couldn't migrate stays on the service.
6. On the service's **Policies** tab, check that the new guardrails appear and that the replaced legacy guardrails are gone.

## Migrate manually

To migrate a legacy guardrail yourself, create a guardrail with the same settings, check that it works, then delete the legacy guardrail. While both exist, both run on each request.

* UI
* REST API

1. On the service's **Policies** tab, click the legacy guardrail. Note its guardrail type, settings, rank, phases, and mode.
2. Open the **New policy** form:
   * To attach the guardrail to the same service, click **New policy** on the service's **Policies** tab.
   * To cover every service of the same type in a schema or catalog, open the **New policy** form from that schema or catalog. See [Create a guardrail](/aws/en/data-governance/unity-catalog/service-policies/manage-guardrails#create-a-guardrail).
3. Enter the settings that you noted, and adjust the ones in [Settings that change when you migrate](#settings-that-change-when-you-migrate). In **Applied to**, select **All account users** to check the same callers as the legacy guardrail.
4. (Optional) To test the guardrail before it enforces anything, expand **Advanced options** and set **Mode** to **Log**. See [Test and monitor guardrails](/aws/en/data-governance/unity-catalog/service-policies/test-and-monitor).
5. Click **Create policy**.
6. If you tested in **Log** mode, open the guardrail, expand **Advanced options**, set **Mode** to **Enforce**, and click **Update policy**.
7. Delete the legacy guardrail. On the service's **Policies** tab, click the legacy guardrail, click **Delete policy**, and confirm.

Create the guardrail with `POST /api/2.1/unity-catalog/policies`, using the settings of the legacy guardrail. The example uses the [`databricks api` command](/aws/en/dev-tools/cli/reference/api-commands) of the Databricks CLI. The following request replaces a legacy Sensitive Data Detection guardrail that blocks US Social Security numbers and credit card numbers in requests to the model service `main.default.team_chat`:

Bash

```
databricks api post /api/2.1/unity-catalog/policies --json '{

"name": "block_ssn_and_cards",

"comment": "Replaces the legacy guardrail on main.default.team_chat",

"on_securable_type": "MODEL_SERVICE",

"on_securable_fullname": "main.default.team_chat",

"for_securable_type": "MODEL_SERVICE",

"policy_type": "POLICY_TYPE_SERVICE",

"to_principals": ["account users"],

"service": {

"builtin": {

"sensitive_data": {

"classifiers": [

{ "classifier_name": "classifiers/system.data_classification.us_ssn" },

{ "classifier_name": "classifiers/system.data_classification.credit_card" }

],

"action": "BLOCK"

}

},

"phases": ["PRE_CALL"],

"mode": "ENFORCE",

"rank": 10

}

}'
```

To test the guardrail first, set `mode` to `LOG`, then change it to `ENFORCE`. See [Edit a guardrail](/aws/en/data-governance/unity-catalog/service-policies/manage-guardrails#edit-a-guardrail). For every field, see [Guardrail fields](/aws/en/data-governance/unity-catalog/service-policies/manage-guardrails#guardrail-fields).

Legacy guardrails aren't part of the published REST API. After the new guardrail works, delete the legacy guardrail from the service's **Policies** tab in the UI.

When you're done, the service's **Policies** tab lists the new guardrail and no longer lists the legacy guardrail. A guardrail attached to the schema or catalog shows an **Inherited** tag.

## Settings that change when you migrate

Some settings work differently on a guardrail. Check them when you recreate a legacy guardrail:

* **Principals**: A legacy guardrail checks every caller. To keep that coverage, set **Applied to** to **All account users**, or `to_principals` to `["account users"]` in the API. To narrow it, choose principals in **Applied to** and **Except for**.
* **Rank**: A guardrail's rank is from 1 to 100. A guardrail without a rank runs after ranked guardrails on the input phase and before them on the output phase. Give each new guardrail a rank that keeps the evaluation order that you want. See [Order of evaluation](/aws/en/data-governance/unity-catalog/service-policies/#order-of-evaluation).
* **Response evaluation**: A legacy guardrail without a **Response evaluation** setting uses streaming evaluation. A guardrail uses full response evaluation unless you select **Streaming evaluation**. To keep streaming, select it on the new guardrail. See [Streaming responses](/aws/en/data-governance/unity-catalog/service-policies/#streaming-responses).
* **Conversation window**: A legacy LLM judge without a **Conversation window** evaluates only the latest message. An LLM-as-a-judge guardrail without one, built-in or custom, evaluates the entire conversation. To keep single-message evaluation, set the **Conversation window** to 1. In the UI, new **Jailbreak** and **Unsafe Content** guardrails default to 1.
* **Ask on model services**: On a model service or model provider service, a custom LLM-as-a-judge guardrail accepts only **Deny**. If the legacy guardrail uses **Ask** on one of these services, use **Deny**. These services can't ask the user for approval, so the legacy guardrail already blocked those requests.