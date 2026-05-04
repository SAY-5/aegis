# ACP Session Shell — Component Architecture

**Author:** Daedalus  
**Date:** 2026-05-04  
**Status:** Draft — design doc for ACP-080  
**Epic:** Phase 3.5 ACP Backend Migration (`.claude/epics/phase-3-5-acp-backend-migration/epic.md`)

---

## 1. Overview

The ACP Session Shell replaces the current `SessionDetailPage` (987 lines, tmux-coupled) with a native ACP control plane. Instead of a terminal mirror, it becomes a multi-tab interface with chat, terminal debug, timeline, and transcript views coordinated through a persistent control rail.

**Key principle from epic §11:** *"The dashboard is not a terminal mirror. It becomes a native ACP control plane with chat, terminal-debug, and operator timeline views."*

---

## 2. Current State vs Target State

### Current (tmux-era)
```
SessionDetailPage.tsx (987 lines)
├── StreamTab (SSE → terminal output)
├── TranscriptViewer (JSONL transcript)
├── ApprovalBanner (permission prompts)
├── PermissionPromptSheet (modal)
├── Sidebar actions (kill, fork, screenshot, slash commands)
└── WebSocket terminal (raw pane output)
```

### Target (ACP-era)
```
AcpSessionShell.tsx
├── ControlRail (persistent sidebar)
│   ├── SessionStateBadge
│   ├── RoleIndicator (driver/observer)
│   ├── ActionButtons (claim/release/transfer)
│   ├── PauseResumeControls
│   ├── TokenMeter
│   ├── ModelProviderStatus
│   └── BackendHealthIndicator
├── TabNavigation (Overview | Chat | Terminal | Timeline | Transcript | Settings)
├── ChatView (default tab)
│   ├── ChatMessageList
│   │   ├── AssistantTextBubble
│   │   ├── ThinkingBlock
│   │   ├── ToolCallCard
│   │   ├── ToolResultCard
│   │   ├── FileDiffCard
│   │   └── ApprovalModal (inline)
│   ├── DriverPromptInput
│   └── TokenUsageBar
├── TerminalDebugView
│   ├── TerminalPassthrough (ACP terminal extension)
│   └── ReadOnlyBadge (observers)
├── TimelineView
│   └── TimelineEventList (audit events with actor attribution)
├── TranscriptView (backward compat, paginated)
└── SettingsView (session-level config)
```

---

## 3. Props Interface

```typescript
interface AcpSessionShellProps {
  /** Aegis session ID (stable primary API/MCP/dashboard ID) */
  sessionId: string;
  /** Initial tab override (default: 'chat') */
  defaultTab?: 'overview' | 'chat' | 'terminal' | 'timeline' | 'transcript' | 'settings';
}
```

The shell is thin — it owns tab routing and passes `sessionId` to every child. All data is fetched via hooks that consume the SSE event stream.

---

## 4. State Management

### 4.1 New Zustand Store: `useAcpSessionStore`

```typescript
interface AcpSessionState {
  // Identity
  sessionId: string | null;
  aegisSessionId: string;
  acpSessionId: string | null;

  // Session state machine
  status: AcpSessionStatus; // 'starting' | 'idle' | 'working' | 'paused' | 'intervention' | 'ended' | 'error'

  // Driver/Observer
  currentRole: 'driver' | 'observer' | null;
  driverActorId: string | null;
  isDriverLocked: boolean;

  // Pause/Intervention
  isPaused: boolean;
  interventionReason: string | null;

  // Chat state
  messages: AcpChatMessage[];
  pendingApproval: AcpApprovalRequest | null;

  // Token usage
  tokenUsage: {
    input: number;
    output: number;
    cacheRead: number;
    cacheWrite: number;
  };

  // Backend health
  modelProvider: string | null;
  modelName: string | null;
  backendHealth: 'healthy' | 'degraded' | 'error';
  lastError: string | null;

  // Timeline
  timelineEvents: AcpTimelineEvent[];

  // Actions
  hydrate: (session: AcpSessionResponse) => void;
  applyEvent: (event: AcpDomainEvent) => void;
  setPendingApproval: (approval: AcpApprovalRequest | null) => void;
  updateTokenUsage: (usage: Partial<AcpSessionState['tokenUsage']>) => void;
}
```

### 4.2 Event Consumption Pattern

The store consumes a **single normalized event stream** from the backend. All views (Chat, Terminal, Timeline, Transcript) derive from the same events.

```typescript
// Hook: useAcpSessionEvents
function useAcpSessionEvents(sessionId: string) {
  const store = useAcpSessionStore();

  useEffect(() => {
    const es = new EventSource(`/v1/sessions/${sessionId}/sse`);

    es.addEventListener('connected', (e) => {
      const data = parseEvent(e);
      store.hydrate(data.session);
    });

    es.addEventListener('message', (e) => {
      const data = parseEvent(e);
      store.applyEvent({
        type: 'assistant_message',
        ...data,
      });
    });

    es.addEventListener('approval', (e) => {
      const data = parseEvent(e);
      store.setPendingApproval(data);
    });

    es.addEventListener('status', (e) => {
      const data = parseEvent(e);
      store.applyEvent({
        type: 'status_change',
        ...data,
      });
    });

    // ... other event types

    return () => es.close();
  }, [sessionId]);

  return store;
}
```

---

## 5. ACP Event → UI Mapping

### 5.1 Chat Events
| ACP Event | UI Action |
|-----------|-----------|
| `assistant_text` | Append `AssistantTextBubble` to chat |
| `assistant_thinking` | Append/update `ThinkingBlock` (collapsible) |
| `tool_call` | Append `ToolCallCard` (name, input, status) |
| `tool_result` | Update matching `ToolCallCard` with result |
| `file_diff` | Append `FileDiffCard` (syntax-highlighted diff) |
| `approval_request` | Show inline `ApprovalModal` + pause input |
| `approval_response` | Update `ToolCallCard` + dismiss modal |
| `token_usage` | Update `TokenUsageBar` incrementally |

### 5.2 State Events
| ACP Event | UI Action |
|-----------|-----------|
| `status_change` | Update `SessionStateBadge`, `ControlRail` |
| `role_change` | Update `RoleIndicator`, enable/disable controls |
| `pause` | Show `PauseBanner`, disable input |
| `resume` | Hide `PauseBanner`, re-enable input |
| `intervention_start` | Show `InterventionBanner`, disable input |
| `intervention_complete` | Hide banner, re-enable input |
| `session_ended` | Show end state, disable all controls |

### 5.3 Timeline Events
| ACP Event | Timeline Entry |
|-----------|---------------|
| `driver_claimed` | 🔐 Actor claimed driver role |
| `driver_released` | 🔓 Actor released driver role |
| `driver_transferred` | 🔄 Driver transferred to actor |
| `prompt_submitted` | 💬 Prompt submitted (truncated) |
| `tool_started` | 🔧 Tool `name` started |
| `tool_completed` | ✅ Tool `name` completed |
| `tool_failed` | ❌ Tool `name` failed |
| `approval_requested` | ⏳ Approval requested |
| `approval_responded` | ✅/❌ Approval responded |
| `session_paused` | ⏸️ Session paused (reason) |
| `session_resumed` | ▶️ Session resumed |
| `acp_protocol_error` | ⚠️ ACP error (details) |

---

## 6. Control Rail Component

```typescript
interface ControlRailProps {
  sessionId: string;
}

// Renders:
// 1. SessionStateBadge (idle/working/paused/intervention/ended)
// 2. RoleIndicator — "Driver: you" or "Observer" with RBAC-gated controls
// 3. ActionButtons — claim/release/transfer (driver only)
// 4. PauseResumeControls — pause/resume (driver only)
// 5. ActiveToolIndicator — current tool name + spinner
// 6. PendingApprovalBadge — "1 approval pending" with jump link
// 7. TokenMeter — input/output/cache bars
// 8. ModelProviderStatus — "Claude 3.5 Sonnet via Anthropic"
// 9. BackendHealthIndicator — green/yellow/red dot
// 10. OwnerMetadata — tenant/owner when authorized
```

### RBAC Gating Rules
- **Driver:** Can claim, release, transfer, pause, resume, send prompts, approve/reject, use terminal
- **Observer:** Can view chat, timeline, transcript, terminal (read-only). Cannot interact.
- **Unauthenticated:** Redirect to login.

---

## 7. Chat View Component

### 7.1 Message Types

```typescript
type AcpChatMessage =
  | { type: 'user_prompt'; id: string; content: string; timestamp: string; actorId: string }
  | { type: 'assistant_text'; id: string; content: string; timestamp: string }
  | { type: 'assistant_thinking'; id: string; content: string; timestamp: string; isActive: boolean }
  | { type: 'tool_call'; id: string; toolName: string; input: unknown; status: 'running' | 'completed' | 'failed'; timestamp: string }
  | { type: 'tool_result'; id: string; toolCallId: string; output: unknown; isError: boolean; timestamp: string }
  | { type: 'file_diff'; id: string; filePath: string; diff: string; timestamp: string }
  | { type: 'approval_request'; id: string; toolCallId: string; description: string; timestamp: string }
  | { type: 'approval_response'; id: string; approved: boolean; actorId: string; timestamp: string }
  | { type: 'system'; id: string; content: string; timestamp: string };
```

### 7.2 Driver Prompt Input

```typescript
interface DriverPromptInputProps {
  sessionId: string;
  disabled: boolean; // true when not driver, paused, intervention, or ended
  onSend: (message: string) => void;
}
```

- Textarea with Shift+Enter for newlines, Enter to send
- Disabled states: observer, paused, intervention, session ended
- Slash commands preserved for backward compat
- Auto-focus on mount for drivers

### 7.3 Token Usage Bar

```typescript
interface TokenUsageBarProps {
  input: number;
  output: number;
  cacheRead: number;
  cacheWrite: number;
  budget?: number; // optional cost ceiling
}
```

- Compact bar at bottom of chat view
- Shows incremental token counts per turn
- Color shifts from green → amber → red as budget approaches

---

## 8. Terminal Debug View

```typescript
interface TerminalDebugViewProps {
  sessionId: string;
  isDriver: boolean; // read-only for observers
}
```

- Uses `TerminalPassthrough` component (existing, refactored for ACP WebSocket)
- Clear visual indication: "🔧 Debug Terminal — not the primary control surface"
- Driver: full input + resize
- Observer: read-only with banner

---

## 9. Timeline View

```typescript
interface TimelineViewProps {
  sessionId: string;
  events: AcpTimelineEvent[];
}
```

- Chronological event list with actor attribution
- Filterable by event type
- Actor name + tenant display for team deployments
- Links to relevant chat messages / tool calls

---

## 10. File Structure

```
dashboard/src/
├── components/acp/                    # New ACP-native components
│   ├── AcpSessionShell.tsx            # Main shell (tab router)
│   ├── ControlRail/
│   │   ├── ControlRail.tsx            # Sidebar container
│   │   ├── SessionStateBadge.tsx      # Status indicator
│   │   ├── RoleIndicator.tsx          # Driver/Observer display
│   │   ├── TokenMeter.tsx             # Token usage bars
│   │   └── BackendHealthIndicator.tsx # Health dot
│   ├── ChatView/
│   │   ├── ChatView.tsx               # Chat container
│   │   ├── ChatMessageList.tsx        # Virtualized message list
│   │   ├── messages/
│   │   │   ├── AssistantTextBubble.tsx
│   │   │   ├── ThinkingBlock.tsx
│   │   │   ├── ToolCallCard.tsx
│   │   │   ├── ToolResultCard.tsx
│   │   │   ├── FileDiffCard.tsx
│   │   │   └── SystemMessage.tsx
│   │   ├── ApprovalInline.tsx         # Inline approval UI
│   │   ├── DriverPromptInput.tsx      # Text input with slash commands
│   │   └── TokenUsageBar.tsx          # Bottom token bar
│   ├── TerminalDebugView.tsx          # Terminal tab (wraps TerminalPassthrough)
│   ├── TimelineView/
│   │   ├── TimelineView.tsx           # Timeline container
│   │   ├── TimelineEvent.tsx          # Single event row
│   │   └── TimelineFilter.tsx         # Event type filter
│   └── shared/
│       ├── PauseResumeControls.tsx    # Pause/resume buttons
│       ├── RoleActionButtons.tsx      # Claim/release/transfer
│       └── InterventionBanner.tsx     # Intervention overlay
├── hooks/
│   ├── useAcpSessionEvents.ts         # SSE event consumer → store
│   ├── useAcpSessionStore.ts          # Zustand store hook
│   └── useAcpActions.ts               # POST /v1/sessions/:id/... actions
├── store/
│   └── acpSessionStore.ts             # Zustand store definition
├── types/
│   └── acp.ts                         # ACP-specific TypeScript types
└── pages/
    └── AcpSessionDetailPage.tsx       # Route wrapper → AcpSessionShell
```

---

## 11. Dependencies (from ACP issue catalog)

| Component | Blocked By | Notes |
|-----------|-----------|-------|
| ACP-080 (Session Shell + Control Rail) | ACP-061 (REST routes) | First M4 issue. Can start architecture now. |
| ACP-081 (Chat View) | ACP-080, ACP-025 (ChatCache) | Chat rendering |
| ACP-082 (Tool/Diff Cards) | ACP-081 | Extends chat |
| ACP-083 (Approval Modal) | ACP-064, ACP-081 | Security-critical |
| ACP-084 (Driver/Observer) | ACP-028, ACP-064, ACP-080 | RBAC-gated |
| ACP-085 (Pause/Resume) | ACP-026, ACP-064, ACP-080 | Security-critical |
| ACP-086 (Terminal Debug) | ACP-047, ACP-080 | Raw terminal parity gate |
| ACP-087 (Timeline) | ACP-023, ACP-080 | Audit surface |
| ACP-088 (Playwright) | ACP-081, ACP-083, ACP-086, ACP-087 | E2E coverage |

**Critical path:** ACP-080 → ACP-081 → {ACP-082, ACP-083, ACP-084, ACP-085} → ACP-088

---

## 12. Migration Strategy

1. **Phase A:** Build `AcpSessionShell` alongside existing `SessionDetailPage`. Route to new shell via feature flag or URL path (`/sessions/:id/acp`).
2. **Phase B:** Once all M4 issues are complete, swap the default route from `SessionDetailPage` → `AcpSessionDetailPage`.
3. **Phase C (M5):** Delete `SessionDetailPage` and tmux-coupled components. Remove `StreamTab`, `TerminalPassthrough` (tmux version), old approval components.

---

## 13. Open Questions

1. **Chat pagination:** Does the backend serve chat history paginated (like current transcript) or as a single snapshot? Affects `ChatMessageList` virtualization strategy.
2. **Thinking block streaming:** Does ACP stream thinking tokens incrementally or deliver the full block at once? Affects `ThinkingBlock` animation.
3. **File diff format:** What format are file diffs in? Unified diff? Structured JSON with old/new content? Affects `FileDiffCard` parsing.
4. **Multi-actor display:** How should the timeline show multiple drivers/observers across tenants? Avatar + name + tenant badge?
5. **Token budget:** Is there a per-session cost ceiling? If so, where does it come from — API or config?

---

## 14. Validation Plan

- [ ] TypeScript strict: zero errors
- [ ] All components have Vitest tests
- [ ] Accessibility: aria labels, keyboard nav, focus trap in modals
- [ ] No bundle size regression (lazy-load TerminalDebugView)
- [ ] Playwright E2E for all ACP event types (ACP-088)
- [ ] RBAC: observer cannot send prompts or approve
- [ ] Dark theme: all components render correctly on `bg-[#0a0a0f]`
