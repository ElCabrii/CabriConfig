---
name: pdfcn
description: Build PDF documents (invoices, receipts, quotes, reports, statements, certificates, resumes, forms) in React apps with pdfcn, a shadcn-compatible registry of PDF components, blocks and themes built on Takumi or Forme. Use when a task creates, styles or renders PDFs in a React, Next.js or TanStack Start project.
---

# pdfcn

pdfcn ships PDF components as copy-in source through the shadcn CLI, like shadcn/ui does for web UI. You own the installed code and adapt it.

## Before you start

- Docs index: `https://www.pdfcn.dev/llms.txt`. Append `.md` to any docs URL for a markdown copy, for example `https://www.pdfcn.dev/docs/installation.md`. Read the page for each component or block you use; don't guess props.
- Check whether the project already renders PDFs, and with which base. Keep using it.
- If the project uses shadcn/ui, also load the `shadcn` skill for registry and `components.json` handling.

## Pick a base

| Base | Namespace | Notes |
| --- | --- | --- |
| Takumi | `@pdfcn/takumi/<item>` | Default choice for new work. `Document` and `Page` come from the installed `@/components/pdf/pdf-primitives`. |
| Forme | `@pdfcn/forme/<item>` | `Document` and `Page` come from `@formepdf/react`. The pdfcn component APIs are the same. |

## Install

```bash
shadcn add @pdfcn/takumi/text              # a component
shadcn add @pdfcn/takumi/invoice-minimal   # a block: a complete document template
```

The registry adds the renderer dependencies and the shared theme utilities. Themes (professional, modern, minimal, executive, corporate, elegant, vivid, forest, blueprint) plug into `PdfcnThemeProvider`. To see everything available, fetch `https://www.pdfcn.dev/r/registry.json`.

## Use

```tsx
import { Document, Page } from "@/components/pdf/pdf-primitives";
import { PdfcnThemeProvider } from "@/components/pdf/theme-provider";
import { Text } from "@/components/pdf/text";

export function Invoice() {
  return (
    <Document>
      <Page size="A4">
        <PdfcnThemeProvider>
          <Text variant="xl">Invoice</Text>
        </PdfcnThemeProvider>
      </Page>
    </Document>
  );
}
```

Useful pieces: `page-header`, `page-footer` and `page-number` repeat on every page; `keep-together` stops a block splitting across pages; `page-break` forces a new page; `data-table`, `key-value`, `graph`, `qrcode`, `signature` and `pdf-image` cover most business documents.

## Verify

Generate a real PDF with the project's own render path (a route, server action or script) and check it: page count, page breaks, fonts, numbers and totals, and overflow on long data. Open it in `agent-browser` and take a screenshot for your report.
