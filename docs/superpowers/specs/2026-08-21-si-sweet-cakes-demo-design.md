# Si Sweet Cakes — Spec Demo Design

## Status
Unsolicited pitch demo. Si Sweet Cakes has not hired MGRTECH SOLUTIONS. This is
not a live client build — it exists to be shown to the prospect to earn the
engagement. Deploy target is a Vercel preview with `noindex`, not production.

## Context

**Business:** Si Sweet Cakes, a solo-operated confeitaria (Brazilian pastry
studio) in Milford, MA. Instagram: [@sisweetcakes](https://www.instagram.com/sisweetcakes/).

Instagram bio (verbatim, pt-BR):
> Bolos em ganache e doces personalizados / Elegância e sabor em perfeita
> harmonia / Encomendas exclusivas via WhatsApp.

Today, 100% of orders happen as a WhatsApp DM negotiation. There is no
published price list, no order form, no site. Her Instagram feed is her only
storefront.

**Feed observations (reviewed directly, screenshot supplied by user on
2026-08-21):**
- Most cake photography is shot on a consistent white subway-tile backdrop —
  neutral, unstyled, close-up on the subject.
- Color range is wide: solid saturated fondant sculpture work (reds, cobalt,
  yellow, purple) alongside doces finos (brigadeiros, alfajores, bonbons) shot
  in muted browns/golds on marble or white surfaces. These are genuinely
  different color registers, not just different products.
- The feed reads dense and maximalist — tight, close, one subject per frame,
  minimal props or styling around the cake itself.
- A small number of posts are portraits of her in her kitchen (not gallery
  material for this build, but worth a future "feita à mão por ela" credit
  line — out of scope now).

**Audience for this page:** the prospect herself, evaluating whether to hire
us — not yet her retail customers. Design and copy should still work for her
real customers (pt-BR, mobile, WhatsApp-native), since the whole pitch is
"this is what your site could be," but there is no live traffic to design
analytics or SEO around yet.

## Hard constraints

- Next.js App Router + TypeScript + Tailwind, single page, pt-BR.
- Mobile-first, designed at 390px before desktop.
- Vercel preview deploy, `noindex`.
- Her photography must carry all the color on the page. The UI recedes.
- No pink-and-gold bakery cliché. No Playfair Display. No Poppins.
- No fabricated prices, hours, phone, email, or review counts/testimonials.
  Anything unknown ships as a visibly incomplete placeholder — never a
  plausible-looking sample value that could ship by accident.
- No About section, no testimonials section.

## Visual direction

**Concept:** the real subject isn't "Brazilian bakery," it's the collision
between a clinical white-tile backdrop and saturated, hand-sculpted fondant —
that contrast is her actual Instagram feed. The page's job is to stay out of
the way of that contrast. Second concept: every sale today happens as an
informal WhatsApp thread. The order form's whole purpose is to replace that
thread with one structured document — so it borrows the visual language of
the artifact that should exist but doesn't: a printed kitchen docket / order
ticket.

**Signature element:** a hairline tile-grid runs the page (referencing the
subway-tile backdrop), and the order form is styled as an order docket —
perforated top edge, monospace fields, a stamped confirmation mark on submit.

**Palette** — neutrals from the tile/grout/kitchen environment, one
restrained ink accent reserved for confirmation/stamp moments only:

| Token | Hex | Use |
|---|---|---|
| `tile` | `#F7F6F2` | page background |
| `grout` | `#CBC7BD` | hairline rules, grid lines, dividers |
| `ink` | `#1D1C19` | primary text |
| `steel` | `#6E6B62` | secondary text, captions |
| `kraft` | `#EAE3D1` | order-form / docket surface |
| `selo` (stamp) | `#A8342A` | CTA + confirmation stamp only — nowhere else |

No gradient, no secondary brand color. Photography is the only saturated
color on the page. Confirmed against the real feed screenshot — no changes
from the original proposal.

**Type** — three roles:

- **Display:** Big Shoulders Display — condensed, industrial, stamped-signage
  character. All-caps headlines and section labels, tight tracking.
- **Body:** Newsreader — quiet text serif, used only for her voice (bio line,
  FAQ answers).
- **Utility/data:** IBM Plex Mono — order numbers, prices, form labels,
  specimen captions under gallery photos.

**Layout:** a loose hairline grid at low opacity runs the full page.
Photography sits in "specimen" cells bounded by grid lines, each with a small
mono caption (e.g. `BOLO — GANACHE DE MARACUJÁ`). Radius is near-zero
everywhere (2px max, stamps/tags only).

**Grid density (updated after feed review):** the specimen grid should run
tighter than a typical airy portfolio — closer to how her own feed reads —
rather than generous whitespace between photos. This applies to the Gallery
section specifically.

**Deliverable:** a `/style-tile` route (not part of the real page) showing
palette swatches, both type scales, one sample specimen card, and one sample
docket stamp, for sign-off before any real section is built.

## Component tree

```
app/page.tsx (single page, pt-BR)
├── Header (sticky, minimal — wordmark + WhatsApp icon-link only)
├── Hero
│   ├── HeroEyebrow (mono: "ENCOMENDAS EXCLUSIVAS")
│   ├── HeroHeadline (condensed display)
│   └── HeroPhoto (full-bleed specimen, strongest fondant shot)
├── Gallery
│   ├── GalleryTabs — "Bolos" | "Doces finos" | "Doces" (her own taxonomy, verbatim)
│   └── SpecimenGrid (tight spacing — see grid density note above)
│       └── SpecimenCard (photo + mono caption tag, per tab)
├── OrderForm  (data model below)
│   ├── DocketHeader (order-ticket framing, perforated-edge visual)
│   ├── OccasionFields
│   ├── ServingsField
│   ├── MassaSelect
│   ├── RecheioSelect
│   ├── ReferenceImageUpload
│   ├── FulfillmentToggle (Retirada / Entrega)
│   ├── DateField (lead-time validation)
│   ├── ContactFields (nome, WhatsApp)
│   ├── NotesField
│   └── SubmitStamp (confirmation state styled as a rubber stamp)
├── MenuTiers
│   └── TierCard × n (structure only — no prices; explicit placeholder state)
├── FAQ
│   └── AccordionItem × n (button aria-expanded pattern)
└── Footer
    └── contact block — phone/email/hours as visible placeholders, WhatsApp link real
```

## Order form data model

Goal: one submission fully replaces the WhatsApp back-and-forth.

```ts
type EncomendaSubmission = {
  // Occasion
  ocasiao: string;              // free text, e.g. "aniversário", "casamento"
  dataEvento: string;           // ISO date — validated against lead time, see below

  // What's being ordered
  categoria: "bolo" | "doces_finos" | "doces"; // matches gallery taxonomy
  porcoes: number;              // "servings" — explicit unit, never "size"
  massa: MassaOption;           // select, enum TBD
  recheio: RecheioOption;       // select, enum TBD
  observacoesSabor?: string;    // free text for anything the enums don't cover

  imagemReferencia?: {          // upload, optional but prominent
    file: File;
    previewUrl: string;
  };

  // Fulfillment
  entrega: "retirada" | "entrega";
  enderecoEntrega?: string;     // required only if entrega === "entrega"

  // Contact — required because this form must stand in for the WhatsApp thread
  nome: string;
  whatsapp: string;             // phone, validated format — this IS the follow-up channel

  observacoesGerais?: string;
};

// TBD — she has never published these; do not invent plausible values
type MassaOption = "__PLACEHOLDER_MASSA_OPTIONS__";
type RecheioOption = "__PLACEHOLDER_RECHEIO_OPTIONS__";
```

**Lead-time validation:**

```ts
const MINIMO_DIAS_ANTECEDENCIA = null; // TBD — confirm with her, do not guess

function validarData(dataEvento: Date, hoje: Date): ValidationResult {
  // rejects any date inside [hoje, hoje + MINIMO_DIAS_ANTECEDENCIA)
  // error copy in pt-BR, states the actual minimum once known
}
```

## Open questions / blockers before this can go live as a real ordering tool

These are known gaps, not oversights — flagged explicitly per the
no-plausible-placeholder rule:

- `massa` and `recheio` option lists — her actual flavor menu is unpublished.
- `MINIMO_DIAS_ANTECEDENCIA` — her real minimum notice window.
- Prices for `MenuTiers` — none exist publicly; tiers ship structurally empty.
- Phone, email, hours — footer placeholders until confirmed.
- Delivery radius/fee, if any.

None of these block building the demo (placeholders render visibly
incomplete); they block treating the demo as production-ready.

## Out of scope for this spec

- About section, testimonials — explicitly excluded per brief.
- The kitchen-portrait photos in her feed (possible future credit line).
- Any backend/order-storage implementation — this spec covers UI and data
  shape only, not where `EncomendaSubmission` goes on submit.
