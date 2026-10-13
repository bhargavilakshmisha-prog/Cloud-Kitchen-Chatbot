# Cloud Kitchen Assistant — source bundle

Exported from the migration console on 2026-10-13T12:29:22.509Z.
7 files · 10.3 KB · json, markdown, tsx, typescript

Each block below matches one path in the repository.

## README.md

_Project overview, stack, layout and known gaps._

```markdown
# Cloud Kitchen Assistant

A conversational assistant for a single-location cloud kitchen. It answers
customer and staff questions about the live menu, order status, prep times,
opening hours, delivery radius and promotions.

## Stack

- Vite + React 18 + TypeScript
- Tailwind CSS
- No server: the assistant runs fully client-side on top of `src/lib/assistantEngine.ts`

## Run locally

```bash
pnpm install
pnpm run dev
```

## Project layout

```
src/
  pages/Index.tsx            chat screen entry point
  components/ChatWindow.tsx  transcript + composer
  lib/assistantEngine.ts     intent resolution over the static kitchen data
  data/menu.json             live menu with availability and prep times
  data/kitchen.config.json   hours, radius, SLA, stations, promotions
```

## Known gaps

- The transcript is not persisted; a reload clears the conversation.
- Unavailable items are read from `data/menu.json` and must be edited by hand.
- Order status is a fixed sample list in `lib/assistantEngine.ts`.

## License

MIT
```

## package.json

_Dependencies and dev/build scripts._

```json
{
  "name": "cloud-kitchen-assistant",
  "private": true,
  "version": "1.4.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "clsx": "^2.1.1",
    "lucide-react": "^0.462.0",
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@types/react": "^18.3.3",
    "@types/react-dom": "^18.3.0",
    "@vitejs/plugin-react-swc": "^3.5.0",
    "autoprefixer": "^10.4.20",
    "postcss": "^8.4.47",
    "tailwindcss": "^3.4.11",
    "typescript": "^5.5.3",
    "vite": "^5.4.1"
  }
}
```

## src/pages/Index.tsx

_Chat screen: transcript state, composer, thinking indicator._

```tsx
import { useEffect, useMemo, useRef, useState } from "react";
import ChatWindow from "@/components/ChatWindow";
import { reply, WELCOME } from "@/lib/assistantEngine";
import type { ChatMessage } from "@/types";

let seq = 0;
const nextId = () => `m-${Date.now()}-${seq++}`;

export default function Index() {
  const [messages, setMessages] = useState<ChatMessage[]>([
    { id: nextId(), role: "assistant", text: WELCOME, createdAt: Date.now() },
  ]);
  const [draft, setDraft] = useState("");
  const [thinking, setThinking] = useState(false);
  const scrollRef = useRef<HTMLDivElement>(null);

  const newest = useMemo(() => messages[messages.length - 1]?.id, [messages]);

  useEffect(() => {
    scrollRef.current?.scrollTo({ top: scrollRef.current.scrollHeight, behavior: "smooth" });
  }, [newest, thinking]);

  const send = (text: string) => {
    const value = text.trim();
    if (!value || thinking) return;
    setDraft("");
    setMessages((prev) => [...prev, { id: nextId(), role: "user", text: value, createdAt: Date.now() }]);
    setThinking(true);
    // Small delay so the answer does not feel instantaneous.
    window.setTimeout(() => {
      const answer = reply(value);
      setMessages((prev) => [
        ...prev,
        {
          id: nextId(),
          role: "assistant",
          text: answer.text,
          intent: answer.intent,
          createdAt: Date.now(),
        },
      ]);
      setThinking(false);
    }, 420);
  };

  return (
    <main className="mx-auto flex h-screen max-w-4xl flex-col px-4 py-6">
      <header className="mb-4">
        <h1 className="text-2xl font-semibold">Cloud Kitchen Assistant</h1>
        <p className="text-sm text-slate-400">Ask about the menu, prep times, hours or your order.</p>
      </header>

      <div ref={scrollRef} className="flex-1 overflow-y-auto rounded-lg border border-slate-800 p-4">
        <ChatWindow messages={messages} thinking={thinking} />
      </div>

      <form
        className="mt-4 flex gap-2"
        onSubmit={(event) => {
          event.preventDefault();
          send(draft);
        }}
      >
        <input
          value={draft}
          onChange={(event) => setDraft(event.target.value)}
          placeholder="Is the laksa still available tonight?"
          className="flex-1 rounded-lg border border-slate-700 bg-slate-900 px-3 py-2"
        />
        <button type="submit" className="rounded-lg bg-amber-400 px-4 py-2 font-semibold text-slate-900">
          Send
        </button>
      </form>
    </main>
  );
}
```

## src/components/ChatWindow.tsx

_Transcript renderer with user/assistant bubble variants._

```tsx
import type { ChatMessage } from "@/types";

interface ChatWindowProps {
  messages: ChatMessage[];
  thinking: boolean;
}

export default function ChatWindow({ messages, thinking }: ChatWindowProps) {
  return (
    <div className="space-y-3" role="log" aria-live="polite">
      {messages.map((message) => (
        <article
          key={message.id}
          className={
            message.role === "user"
              ? "ml-auto max-w-[80%] rounded-lg bg-amber-400 px-3 py-2 text-slate-900"
              : "max-w-[80%] rounded-lg border border-slate-800 bg-slate-900 px-3 py-2"
          }
        >
          {message.intent ? (
            <p className="mb-1 text-[11px] uppercase tracking-widest text-slate-500">{message.intent}</p>
          ) : null}
          <p className="whitespace-pre-line text-sm leading-relaxed">{message.text}</p>
        </article>
      ))}

      {thinking ? (
        <p className="text-sm text-slate-500" aria-live="polite">
          Checking the kitchen board…
        </p>
      ) : null}
    </div>
  );
}
```

## src/lib/assistantEngine.ts

_Intent resolution over menu, hours, radius, promos and orders._

```typescript
import menu from "@/data/menu.json";
import config from "@/data/kitchen.config.json";

export const WELCOME =
  "Hi, this is Ember Lane Cloud Kitchen. I can check the menu, prep times, opening hours, delivery radius and promo codes. What do you need?";

export interface AssistantReply {
  text: string;
  intent: string;
}

const money = (value: number) => `$${value.toFixed(2)}`;

function menuItem(query: string) {
  const needle = query.toLowerCase();
  return menu.items.find((item) => needle.includes(item.name.toLowerCase().split(" ")[0]));
}

export function reply(input: string): AssistantReply {
  const text = input.toLowerCase();

  if (/hours|open|close|late/.test(text)) {
    return {
      intent: "hours",
      text: `We take orders ${config.openHour}:00–${config.closeHour}:00, seven days a week.`,
    };
  }

  if (/deliver|radius|area|ship/.test(text)) {
    return {
      intent: "delivery",
      text: `Delivery covers a ${config.radiusKm} km radius of the kitchen. Beyond that, pickup only.`,
    };
  }

  if (/promo|discount|coupon|offer/.test(text)) {
    return {
      intent: "promotions",
      text: config.promotions.map((promo) => `${promo.code} — ${promo.description}`).join("\n"),
    };
  }

  if (/where|status|order/.test(text)) {
    return {
      intent: "order_status",
      text: "Orders move queued → preparing → ready. Give me the CK-#### id and I will read the board.",
    };
  }

  if (/prep|how long|wait|time/.test(text)) {
    const item = menuItem(text);
    if (item) {
      return { intent: "prep_time", text: `${item.name} takes about ${item.prepMinutes} minutes on the ${item.station} station.` };
    }
    return { intent: "prep_time", text: `Our service target is ${config.prepSlaMinutes} minutes from accept to hand-off.` };
  }

  if (/vegan|vegetarian|gluten|allerg/.test(text)) {
    const matches = menu.items.filter((item) => item.tags.some((tag) => text.includes(tag)));
    return {
      intent: "dietary",
      text: matches.length
        ? matches.map((item) => `${item.name} — ${item.tags.join(", ")}`).join("\n")
        : "Tell me the restriction and I will filter the menu for it.",
    };
  }

  const item = menuItem(text);
  if (item) {
    return {
      intent: "menu_lookup",
      text: item.available
        ? `${item.name} is available at ${money(item.price)} (${item.station} station).`
        : `${item.name} is 86'd right now — the ${item.station} station is out of stock.`,
    };
  }

  return {
    intent: "fallback",
    text: "I did not catch that. Try a dish name, or ask about hours, delivery radius, promos or an order id.",
  };
}
```

## src/data/menu.json

_12 items with station, price, prep time, tags, availability._

```json
{
  "updatedAt": "2026-10-12T18:40:00Z",
  "items": [
    { "id": "m-01", "name": "Smoky Paneer Tikka Bowl", "station": "grill", "price": 14.9, "prepMinutes": 12, "tags": ["veg", "high-protein"], "available": true },
    { "id": "m-02", "name": "Charred Broccolini", "station": "grill", "price": 9.5, "prepMinutes": 8, "tags": ["vegan", "gluten-free"], "available": true },
    { "id": "m-03", "name": "Butter Chicken Skewers", "station": "grill", "price": 16.5, "prepMinutes": 14, "tags": ["high-protein", "contains-dairy"], "available": true },
    { "id": "m-04", "name": "Wok-Fired Katsu Sando", "station": "wok", "price": 13.75, "prepMinutes": 11, "tags": ["signature"], "available": true },
    { "id": "m-05", "name": "Laksa Noodle Pot", "station": "wok", "price": 15.5, "prepMinutes": 13, "tags": ["spicy", "contains-shellfish"], "available": true },
    { "id": "m-06", "name": "Sesame Soba Bowl", "station": "wok", "price": 12, "prepMinutes": 9, "tags": ["vegan", "contains-sesame"], "available": true },
    { "id": "m-07", "name": "Miso Corn Ribs", "station": "fryer", "price": 8.25, "prepMinutes": 7, "tags": ["vegan"], "available": false },
    { "id": "m-08", "name": "Crispy Tofu Bites", "station": "fryer", "price": 9.9, "prepMinutes": 8, "tags": ["vegan", "gluten-free"], "available": true },
    { "id": "m-09", "name": "Salt & Pepper Fries", "station": "fryer", "price": 6.5, "prepMinutes": 6, "tags": ["vegan"], "available": true },
    { "id": "m-10", "name": "Burrata Grain Bowl", "station": "cold", "price": 13.25, "prepMinutes": 5, "tags": ["veg", "contains-dairy"], "available": false },
    { "id": "m-11", "name": "Cucumber Kimchi Salad", "station": "cold", "price": 7.9, "prepMinutes": 4, "tags": ["vegan", "spicy", "gluten-free"], "available": true },
    { "id": "m-12", "name": "Mango Sticky Rice", "station": "cold", "price": 8.5, "prepMinutes": 6, "tags": ["veg", "gluten-free"], "available": true }
  ]
}
```

## src/data/kitchen.config.json

_Hours, delivery radius, prep SLA and station loads._

```json
{
  "name": "Ember Lane Cloud Kitchen",
  "openHour": 11,
  "closeHour": 23.5,
  "radiusKm": 6,
  "prepSlaMinutes": 18,
  "maxConcurrentTickets": 24,
  "stations": [
    { "id": "grill", "name": "Grill", "load": 78, "tickets": 3 },
    { "id": "wok", "name": "Wok", "load": 62, "tickets": 2 },
    { "id": "fryer", "name": "Fryer", "load": 88, "tickets": 2 },
    { "id": "cold", "name": "Cold line", "load": 41, "tickets": 1 }
  ],
  "promotions": [
    { "code": "EMBER15", "description": "15% off any wok station bowl before 17:00", "activeUntil": "2026-11-30" },
    { "code": "LATELANE", "description": "Free Mango Sticky Rice on orders above $40 after 21:30", "activeUntil": "2026-12-15" }
  ]
}
```
