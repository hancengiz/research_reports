# Stagehand PDF Capture Skill

This skill enables Claude Code agents to navigate to web pages and save them as PDFs using Stagehand browser automation.

## Prerequisites

Before using this skill, ensure:
1. Stagehand is installed: `npm install @browserbasehq/stagehand`
2. Environment variables are set:
   - `BROWSERBASE_API_KEY` (optional, for cloud browser)
   - `BROWSERBASE_PROJECT_ID` (optional, for cloud browser)

## Usage

When a user asks to capture a webpage as a PDF, use this skill to:
1. Navigate to the specified URL
2. Wait for the page to fully load
3. Save the page as a PDF file

## Implementation

Create a script in `/tmp` that:
- Initializes Stagehand with appropriate environment (LOCAL or BROWSERBASE)
- Navigates to the target URL
- Uses page.pdf() to print directly (no scrolling needed)
- Generates and saves a PDF

**Note**: Always create temporary scripts in `/tmp` directory to avoid cluttering the project.

## Example Code Template

```typescript
import { Stagehand } from "@browserbasehq/stagehand";

interface PDFCaptureOptions {
  url: string;
  outputPath: string;
  format?: 'A4' | 'Letter' | 'Legal';
  printBackground?: boolean;
  margin?: {
    top?: string;
    right?: string;
    bottom?: string;
    left?: string;
  };
}

async function capturePDF(options: PDFCaptureOptions) {
  const {
    url,
    outputPath,
    format = 'A4',
    printBackground = true,
    margin = { top: '1cm', right: '1cm', bottom: '1cm', left: '1cm' }
  } = options;

  // Initialize Stagehand
  const stagehand = new Stagehand({
    env: process.env.BROWSERBASE_API_KEY ? "BROWSERBASE" : "LOCAL",
    apiKey: process.env.BROWSERBASE_API_KEY,
    projectId: process.env.BROWSERBASE_PROJECT_ID,
    headless: true,
  });

  try {
    await stagehand.init();
    const page = stagehand.page;

    console.log(`Navigating to ${url}...`);
    await page.goto(url, { waitUntil: 'networkidle' });

    console.log(`Printing to PDF at ${outputPath}...`);
    // Simply use page.pdf() - it uses print media CSS automatically
    await page.pdf({
      path: outputPath,
      format,
      printBackground,
      margin,
    });

    console.log(`✓ PDF saved successfully`);

    return outputPath;
  } catch (error) {
    console.error(`Error capturing PDF: ${error}`);
    throw error;
  } finally {
    await stagehand.close();
  }
}

// Example usage
(async () => {
  await capturePDF({
    url: "https://github.blog/octoverse/",
    outputPath: "/tmp/octoverse-report.pdf",
    format: "A4",
    printBackground: true
  });
})();
```

## Batch Capture Example

```typescript
async function captureMultiplePages(pages: Array<{ url: string; filename: string }>, outputDir = '/tmp') {
  const stagehand = new Stagehand({
    env: process.env.BROWSERBASE_API_KEY ? "BROWSERBASE" : "LOCAL",
    apiKey: process.env.BROWSERBASE_API_KEY,
    projectId: process.env.BROWSERBASE_PROJECT_ID,
    headless: true,
  });

  try {
    await stagehand.init();
    const page = stagehand.page;

    for (const { url, filename } of pages) {
      console.log(`Processing ${url}...`);
      await page.goto(url, { waitUntil: 'networkidle' });
      await page.pdf({
        path: `${outputDir}/${filename}`,
        format: 'A4',
        printBackground: true,
        margin: { top: '1cm', right: '1cm', bottom: '1cm', left: '1cm' }
      });
      console.log(`✓ Saved ${filename}`);
    }
  } finally {
    await stagehand.close();
  }
}

// Usage for Octoverse reports - scripts created in /tmp
await captureMultiplePages([
  { url: "https://octoverse.github.com/2022/", filename: "octoverse-2022.pdf" },
  { url: "https://octoverse.github.com/2019/", filename: "octoverse-2019.pdf" },
  { url: "https://octoverse.github.com/2018/", filename: "octoverse-2018.pdf" },
]);
```

## Advanced: Using Stagehand AI for Dynamic Content

For complex pages that require interaction before PDF capture:

```typescript
async function captureWithInteraction(url: string, outputPath: string, instructions: string) {
  const stagehand = new Stagehand({
    env: process.env.BROWSERBASE_API_KEY ? "BROWSERBASE" : "LOCAL",
    apiKey: process.env.BROWSERBASE_API_KEY,
    projectId: process.env.BROWSERBASE_PROJECT_ID,
  });

  try {
    await stagehand.init();
    const page = stagehand.page;

    await page.goto(url);

    // Use Stagehand's AI-powered act() for interactions
    // Example: "scroll to the bottom", "click on 'Show More'", etc.
    if (instructions) {
      await stagehand.act({ action: instructions });
      await page.waitForTimeout(2000); // Wait for content to load
    }

    await page.pdf({
      path: outputPath,
      format: 'A4',
      printBackground: true,
    });

    console.log(`✓ PDF saved to ${outputPath}`);
  } finally {
    await stagehand.close();
  }
}

// Example: Capture a page after expanding all sections
await captureWithInteraction(
  "https://octoverse.github.com/2022/",
  "octoverse-2022-full.pdf",
  "scroll down slowly to load all lazy-loaded images"
);
```

## Key Features

1. **Automatic Content Loading**: Handles lazy-loaded content through scrolling
2. **Network Idle Wait**: Ensures all network requests complete before PDF generation
3. **Custom Page Sizes**: Supports A4, Letter, Legal, and custom dimensions
4. **Print Background**: Includes background graphics and colors
5. **Batch Processing**: Can capture multiple pages in sequence
6. **AI-Powered Interactions**: Use natural language to interact with pages before capture

## Common Use Cases

### 1. Capture Octoverse Web Reports
```bash
# Create a script to capture all web-only Octoverse reports
node scripts/capture-octoverse-pdfs.js
```

### 2. Archive Blog Posts
```bash
# Capture GitHub blog posts related to Octoverse
node scripts/capture-blog-posts.js
```

### 3. Snapshot Research Papers
```bash
# Capture web-based research papers or documentation
node scripts/capture-research.js
```

## Error Handling

```typescript
async function safePDFCapture(url: string, outputPath: string) {
  const maxRetries = 3;
  let attempt = 0;

  while (attempt < maxRetries) {
    try {
      await capturePDF({ url, outputPath });
      return;
    } catch (error) {
      attempt++;
      console.error(`Attempt ${attempt} failed: ${error}`);
      if (attempt >= maxRetries) {
        throw new Error(`Failed to capture PDF after ${maxRetries} attempts`);
      }
      await new Promise(resolve => setTimeout(resolve, 2000 * attempt)); // Exponential backoff
    }
  }
}
```

## Tips

1. **Use Screen Media for Interactive Content**: Some pages look better with screen media
   ```typescript
   await page.emulateMedia({ media: 'screen' });
   await page.pdf({ path: 'output.pdf' });
   ```

2. **Wait for Specific Elements**: Use `waitForSelector` for dynamic content
   ```typescript
   await page.waitForSelector('.article-content');
   ```

3. **Handle Large Pages**: Set appropriate timeout for large pages
   ```typescript
   await page.goto(url, { waitUntil: 'networkidle', timeout: 60000 });
   ```

4. **Optimize for Print**: Some sites have print-specific CSS
   ```typescript
   await page.emulateMedia({ media: 'print' });
   ```

## Integration with This Project

This skill is particularly useful for:
- Capturing web-only Octoverse reports (2016-2019, 2022-2023)
- Archiving GitHub blog posts about Octoverse
- Creating PDF backups of interactive reports
- Building a complete offline archive of all Octoverse content

## Related Tools

- **Playwright MCP**: For more granular browser control
- **Browserbase**: Cloud browser infrastructure for scalable captures
- **pdf-lib**: For post-processing and merging PDFs

---

*This skill integrates with the Reports Analyzer project to enable comprehensive capture of GitHub Octoverse reports and related content.*
