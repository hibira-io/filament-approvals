# hibira-io/filament-approvals

<img src="art/cover.jpg" alt="AI approvals inbox for Filament" class="filament-hidden">

[![ci](https://github.com/hibira-io/filament-approvals/actions/workflows/ci.yml/badge.svg)](https://github.com/hibira-io/filament-approvals/actions/workflows/ci.yml)

A live inbox in your [Filament](https://filamentphp.com) panel for the
[Laravel AI SDK](https://github.com/laravel/ai)'s tool approvals, on
[Hibira](https://hibira.io).

When an agent wants to run a tool that needs a person's OK, such as a refund
over $20 or deleting an account, the SDK pauses the turn. This package puts
that pause in front of your team, lets them approve, reject or edit it, and
carries the agent on with their decision.

- **Approvals inbox** in your panel, live over Hibira: new requests appear
  the moment the agent pauses, with a badge and a notification anywhere in
  the panel.
- **Approve, reject with a reason, or edit the arguments** of each tool call.
  The reason goes back to the model as the tool's result.
- **See who else is looking**: reviewers online, and who has the same request
  open, so two people don't decide the same refund.
- **Phone and browser notifications** with Hibira Push, only to approvers who
  don't have the panel open. They name the agent and the tool; the
  arguments stay in the panel.
- **The agent carries on by itself** on your queue once every call is
  decided, and streams the rest of its answer to your user when you use
  [hibira-io/laravel](https://github.com/hibira-io/laravel)'s AI bridge.
- **Safe with more than one reviewer**: a turn is resumed once, decisions
  can't change after it is sent, and a turn answered somewhere else (such as
  in your app's own chat) isn't resumed again.
- In English, 繁體中文, 简体中文, 日本語, 한국어, ไทย and Tiếng Việt.

Supports Filament 3.3, 4 and 5 on Laravel 12 and 13 (the Laravel AI SDK
needs PHP 8.3 and Laravel 12+). Requests are stored in your own database;
Hibira only delivers them live.

## Features

### A live approvals inbox

Paused tool calls land in **AI approvals** the moment the agent stops, with
a count in the navigation. Waiting requests are on one tab and decided ones
on **History**, so nobody has to refresh to see new work.

![Approvals inbox: two agents waiting, a refund and a cancellation](art/inbox-list.png)

### See who else is looking

The inbox shows which other reviewers are online, and a request shows who
else has it open right now, so two people don't decide the same refund.

![A refund request: the reason it needs a manager, its arguments, and Ben also reviewing it](art/reviewers.png)

### Approve, reject with a reason, or edit

Decide each tool call on its own, or all of them at once. A rejection can
carry a reason, which goes back to the model as the tool's result, so the
agent can tell your user why.

![Rejecting the email with a reason: Send it after the refund settles](art/reject.png)

**Edit** changes the arguments before the tool runs, such as a smaller
refund. The request keeps what the agent asked for next to what will run,
and who changed it.

![The refund edited from $49.99 to $25.00, shown next to the original arguments](art/edit.png)

### The agent carries on by itself

Once every call has a decision, **Send decisions** resumes the agent on your
queue. With [hibira-io/laravel](https://github.com/hibira-io/laravel)'s AI
bridge, the rest of its answer streams to your user's chat. The request
moves to History with who decided it, and decisions can't change after
they are sent.

![The request marked Done, decided by Ada](art/sent.png)

### Notifications in the panel and on phones

A notification appears anywhere in the panel when a request arrives. With
Hibira Push, approvers who don't have the panel open get a phone or browser
notification naming the agent and the tool; the arguments stay in the
panel.

### Safe with more than one reviewer

A turn is resumed once, even if two reviewers press send. A turn already
answered somewhere else, such as in your app's own chat, isn't resumed
again. If the agent fails after an approved tool ran, the request shows the
error and waits for a reviewer to choose **Try again**, so nothing runs
twice by accident.

## Install

```sh
composer require hibira-io/filament-approvals
php artisan hibira:install
php artisan migrate
```

`hibira:install` (from [hibira-io/laravel](https://github.com/hibira-io/laravel))
adds the `HIBIRA_*` settings to `.env`. Copy the app ID, key and secret from
your app page on [hibira.io/portal](https://hibira.io/portal) (the free plan
needs no card), and check them with `php artisan hibira:check`.

Add both plugins to your panel. `HibiraPlugin` from
[hibira-io/filament](https://github.com/hibira-io/filament) connects the
panel to Hibira; `HibiraApprovalsPlugin` adds the inbox.

```php
use App\Models\User;
use Hibira\Filament\HibiraPlugin;
use Hibira\FilamentApprovals\HibiraApprovalsPlugin;

public function panel(Panel $panel): Panel
{
    return $panel
        // ...
        ->plugins([
            HibiraPlugin::make(),
            HibiraApprovalsPlugin::make()
                ->approvers(fn () => User::where('is_admin', true)->get()),
        ]);
}
```

Run a queue worker (`php artisan queue:work`): decided turns resume there.

## Make a tool ask first

This is the Laravel AI SDK's own feature; nothing here is specific to this
package. Implement `Approvable` on the tool:

```php
use Laravel\Ai\Approvals\Approval;
use Laravel\Ai\Concerns\InteractsWithApprovals;
use Laravel\Ai\Contracts\Approvable;
use Laravel\Ai\Contracts\Tool;

class IssueRefund implements Approvable, Tool
{
    use InteractsWithApprovals;

    protected function needsApproval(Request $request): Approval|bool
    {
        return $request['amount'] <= 2000
            ? false
            : Approval::required('Refunds over $20 need a manager.');
    }

    // ...
}
```

The agent must remember conversations (`RemembersConversations`), so the
paused turn can be resumed. Prompt it as usual, with `prompt()`, `stream()`,
`queue()` or `broadcast()`. When it pauses, the request shows up in
**AI approvals** in your panel. Tell your user it is waiting: the response's
`pendingApprovals`, or the `tool_approval_request` stream event.

## Recipe: gate database writes

An agent that answers questions from your database can run its reads by
itself and ask a supervisor before anything changes. The reviewer sees the
exact statement and an estimated row count, and the tool runs the statement
it was approved with (an edit in the inbox is a new statement the reviewer
wrote). A misjudged read fails instead of writing, because reads run in a
read-only transaction. PostgreSQL shown; use a database user with only the
rights the agent should have.

```php
use Illuminate\Contracts\JsonSchema\JsonSchema;
use Illuminate\Support\Facades\DB;
use Laravel\Ai\Approvals\Approval;
use Laravel\Ai\Concerns\InteractsWithApprovals;
use Laravel\Ai\Contracts\Approvable;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Tools\Request;

class RunSql implements Approvable, Tool
{
    use InteractsWithApprovals;

    public function description(): string
    {
        return 'Run one SQL statement on the shop database. Writes wait for a supervisor.';
    }

    public function schema(JsonSchema $schema): array
    {
        return ['sql' => $schema->string()->required()];
    }

    protected function needsApproval(Request $request): Approval|bool
    {
        if (self::isRead($request['sql'])) {
            return false;
        }

        return Approval::required('Changes about '.self::estimateRows($request['sql']).' rows.');
    }

    public function handle(Request $request): string
    {
        $sql = $request['sql'];

        if (self::isRead($sql)) {
            return DB::transaction(function () use ($sql) {
                DB::statement('SET TRANSACTION READ ONLY');

                return json_encode(array_slice(DB::select($sql), 0, 200));
            });
        }

        // Only reached after a supervisor approved this exact statement.
        return 'Changed '.DB::affectingStatement($sql).' rows.';
    }

    /** One SELECT/WITH/EXPLAIN statement, with no words that write. Anything unsure is a write. */
    private static function isRead(string $sql): bool
    {
        $sql = trim($sql, " \t\n\r;");

        return ! str_contains($sql, ';')
            && preg_match('/^(SELECT|WITH|EXPLAIN|SHOW)\b/i', $sql)
            && ! preg_match('/\b(INSERT|UPDATE|DELETE|MERGE|CREATE|ALTER|DROP|TRUNCATE|GRANT|REVOKE|COPY|CALL|INTO|ANALYZE|SET|NEXTVAL|SETVAL|FOR\s+(UPDATE|SHARE))\b/i', $sql);
    }

    /** Dry run in a transaction that is always rolled back. */
    private static function estimateRows(string $sql): int|string
    {
        DB::beginTransaction();
        try {
            return DB::affectingStatement($sql);
        } catch (\Throwable) {
            return 'an unknown number of';
        } finally {
            DB::rollBack();
        }
    }
}
```

The dry run executes the statement and rolls it back, so keep it off
statements with side effects outside the database. For a stricter
classifier, a SHA-256 binding of the approved statement, and the same gate
in JavaScript or Python, see
[`@hibira-io/approvals/sql`](https://github.com/hibira-io/approvals#gate-database-writes)
and the guide at
[hibira.io/use-cases/database-write-approvals](https://hibira.io/use-cases/database-write-approvals).

## Options

```php
HibiraApprovalsPlugin::make()
    // Who may decide. Gets the request too, so you can split by tool.
    ->authorize(fn (User $user, ?ApprovalRequest $request) => $user->can('approve-ai-actions'))

    // Who to notify. Push goes to their Hibira Push user id (their key).
    ->approvers(fn (ApprovalRequest $request) => User::role('manager')->get())

    // Hibira Push to approvers who don't have the panel open (on by default
    // when HIBIRA_PUSH_* is set). Pass evenWhenOnline: true to push everyone.
    ->pushNotifications(true, evenWhenOnline: false)

    // Also keep a Filament database notification (needs databaseNotifications()).
    ->databaseNotifications()

    // The notification anywhere in the panel. On by default.
    ->toasts()

    ->navigationGroup('AI')
    ->navigationSort(5);
```

Approvers' devices register for Hibira Push with the
[web](https://github.com/hibira-io/hibira-push-web),
[iOS](https://github.com/hibira-io/hibira-push-ios) or
[Android](https://github.com/hibira-io/hibira-push-android) SDK and
`setUserId`; hibira-io/laravel serves their user tokens when you set
`HIBIRA_PUSH_TOKEN_ROUTE`.

Only some agents? Publish the config and list them:

```sh
php artisan vendor:publish --tag=hibira-approvals-config
```

```php
'agents' => [App\Ai\Agents\SupportAgent::class],
```

## How the agent is resumed

When every paused call has a decision and a reviewer sends them, a queued
job runs, on `hibira-approvals.queue` if you set one:

```php
app($agentClass)->continue($conversationId, as: $user)->prompt($decisions);
```

With hibira-io/laravel's AI bridge installed, it streams the rest of the
turn to the user's channel instead, with `broadcastNow()`, so your chat UI
picks the answer up live. Choose another channel, or none:

```php
use Hibira\FilamentApprovals\HibiraApprovals;

HibiraApprovals::broadcastUsing(fn (ApprovalRequest $request, ?object $user) => new PrivateChannel("support.{$request->conversation_id}"));
```

If your agent needs constructor arguments, or you resume it some other way,
take over in a service provider's `boot()`:

```php
use Laravel\Ai\Approvals\Decisions;

HibiraApprovals::resumeUsing(function (ApprovalRequest $request, Decisions $decisions, ?object $user) {
    SupportAgent::for($request->user())->continue($request->conversation_id, as: $user)->prompt($decisions);
});
```

The job runs once. If the agent fails after an approved tool already ran,
running the same decisions again could run it twice, so the request shows
as failed with the error, and a reviewer chooses **Try again**. Before
resuming, the job checks the conversation still waits on those calls.

## Channels

| Channel | Type | For |
| --- | --- | --- |
| `private-hibira-approvals.{panel}.inbox` | private | new and decided requests |
| `presence-hibira-approvals.{panel}.reviewers` | presence | reviewers with the panel open; used to skip their push |
| `presence-hibira-approvals.{panel}.request.{id}` | presence | who has a request open |

All three are authorized for users who can use the panel and pass
`authorize()`. Events carry the request id, agent and tool names only; the
browser fetches the arguments through the panel.

The channels and the `approval` event follow the
[Hibira approvals protocol](https://github.com/hibira-io/approvals/blob/main/PROTOCOL.md),
which the JavaScript and Python packages in
[hibira-io/approvals](https://github.com/hibira-io/approvals) (Vercel AI SDK,
Mastra, LangGraph, React and Vue inboxes) and the Hibira MCP server's
`request_approval` tool speak too.

## Translations

```sh
php artisan vendor:publish --tag=hibira-approvals-translations
```

## 中文摘要

Filament 3.3/4/5 外掛，把 [Laravel AI SDK](https://github.com/laravel/ai) 的工具審核（tool approvals）變成面板裡的即時審核收件匣。
AI 代理要執行需要人同意的工具（例如超過 20 美元的退款）時會暫停，請求立刻出現在「AI approvals」頁：
可以逐項核准、附理由拒絕（理由會回給模型），或修改參數後再執行；畫面上看得到還有哪些審核者在線、誰也開著同一筆請求。
全部決定後按「Send decisions」，代理會在佇列裡自己接著跑，搭配 hibira-io/laravel 的 AI bridge 可以把後續回答即時串流給使用者。
有新請求時面板內會跳通知，沒開面板的審核者可透過 Hibira Push 收到手機或瀏覽器推播（只寫代理和工具名稱，不含參數）。
多位審核者同時操作也安全：同一輪只會恢復一次，失敗時要由審核者手動「Try again」。資料存在你自己的資料庫，Hibira 只負責即時傳送。

## License

MIT. See [LICENSE](LICENSE).
