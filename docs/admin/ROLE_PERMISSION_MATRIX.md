# Role and Permission Matrix

**Status:** The eight roles are **confirmed**. The assignments are **proposed**, except for the approved guest limits and the self-approval exception. Every permission is enforced by the backend; the user interface only hides what is not available.

## 1. Rules

- A registered account has `USER` and can also have staff roles. `GUEST` cannot be combined with other roles.
- Permissions are the union of the roles. Anything not listed is denied.
- `SUPER_ADMIN` is not a bypass: resource rules and auditing also apply.
- **Own** means only the user's own data. **Audit** means allowed and always recorded.

Columns: SA `SUPER_ADMIN`, AD `ADMIN`, CE `CONTENT_EDITOR`, RV `REVIEWER`, TR `TRANSLATOR`, MO `MODERATOR`, US `USER`, GU `GUEST`.

## 2. Player Permissions

| Permission | SA | AD | CE | RV | TR | MO | US | GU |
|---|---|---|---|---|---|---|---|---|
| `recipe:read` (published, lock rules apply) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| `lesson:play` | Own | Own | Own | Own | Own | Own | Own | Own |
| `kitchen:use` (cooking, lists, pantry, notes) | Own | Own | Own | Own | Own | Own | Own | Own |
| `match:training` | Own | Own | Own | Own | Own | Own | Own | Own |
| `match:play` (ranked, friendly, casual) | Own | Own | Own | Own | Own | Own | Own | No |
| `leaderboard:read` | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| `leaderboard:participate` | Own | Own | Own | Own | Own | Own | Own | No |
| `social:use` | Own | Own | Own | Own | Own | Own | Own | No |
| `shop:purchase` | Own | Own | Own | Own | Own | Own | Own | Own |
| `assistant:static` | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| `assistant:generative` | Own | Own | Own | Own | Own | Own | Own | No |
| `account:manage` (edit, export, delete) | Own | Own | Own | Own | Own | Own | Own | Own |
| `report:create` | Yes | Yes | Yes | Yes | Yes | Yes | Yes | No |

## 3. Content Permissions

| Permission | SA | AD | CE | RV | TR | MO | US | GU |
|---|---|---|---|---|---|---|---|---|
| `content:read-draft` | Yes | Yes | Yes | Yes | Yes | No | No | No |
| `content:edit` (recipes, questions, ingredients, techniques) | Audit | Audit | Audit | No | No | No | No | No |
| `content:translate` | Audit | Audit | Audit | No | Audit | No | No | No |
| `content:submit` | Audit | Audit | Audit | No | Audit | No | No | No |
| `content:review` (approve or return) | Audit | Audit | No | Audit | No | No | No | No |
| `content:verify-safety` (nutrition, allergens, food safety) | Audit | Audit | No | Audit | No | No | No | No |
| `content:publish` and rollback | Audit | Audit | No | No | No | No | No | No |
| `content:withdraw` (emergency) | Audit | Audit | No | Audit | No | No | No | No |
| `content:archive` | Audit | Audit | No | No | No | No | No | No |
| `media:manage` | Audit | Audit | Audit | No | No | No | No | No |
| `import:dry-run` | Audit | Audit | Audit | No | No | No | No | No |
| `import:execute` (creates drafts only) | Audit | Audit | No | No | No | No | No | No |

## 4. Administration Permissions

| Permission | SA | AD | CE | RV | TR | MO | US | GU |
|---|---|---|---|---|---|---|---|---|
| `dashboard:read` | Yes | Yes | Yes | Yes | Yes | Yes | No | No |
| `user:read` | Audit | Audit | No | No | No | Audit | No | No |
| `user:suspend` | Audit | Audit | No | No | No | Audit | No | No |
| `role:assign` (staff roles except `SUPER_ADMIN`) | Audit | No | No | No | No | No | No | No |
| `role:assign-super-admin` | Audit | No | No | No | No | No | No | No |
| `report:handle` | Audit | Audit | No | No | No | Audit | No | No |
| `ranking:exclude` | Audit | Audit | No | No | No | Audit | No | No |
| `wallet:correct` | Audit | Audit | No | No | No | No | No | No |
| `config:read` | Yes | Yes | No | No | No | No | No | No |
| `config:game` and `config:economy` | Audit | Audit | No | No | No | No | No | No |
| `config:ai` (quotas, budgets, activation) | Audit | No | No | No | No | No | No | No |
| `config:security` | Audit | No | No | No | No | No | No | No |
| `usage:read` | Yes | Yes | No | No | No | No | No | No |
| `audit:read` | Audit | Audit | No | No | No | No | No | No |

## 5. Resource Rules

| Rule | Applies to |
|---|---|
| The author of a revision cannot approve it (one exception, below) | `content:review` |
| Allergen and food safety content needs `content:verify-safety` before approval | `content:review` |
| Staff cannot suspend or change equal or higher staff | `user:suspend`, `role:assign` |
| Nobody can change their own roles or correct their own wallet | `role:assign`, `wallet:correct` |
| The last active `SUPER_ADMIN` cannot be removed | `role:assign-super-admin`, `user:suspend` |

**Exception for `SUPER_ADMIN`:** with only one administrator, the first rule would block every publication. `SUPER_ADMIN` can approve their own work as an explicit exception: a reason is mandatory, the action has its own audit type (`SELF_APPROVAL`), and the content shows it. No other role can do this, and safety checks still apply. **(proposed)** The exception is disabled once a second reviewer exists.

Staff accounts can play. To avoid unfair advantage, accounts with access to answers (`content:read-draft`) should not appear in public competitive rankings **(proposed)**.
