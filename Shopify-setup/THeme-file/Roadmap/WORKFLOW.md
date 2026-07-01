# 🛠️ RECOMMENDED SHOPIFY DEVELOPMENT WORKFLOW
## Shopify CLI + GitHub Integration: The Unified Strategy

When developing a high-fidelity custom store like **Elite Ti**, the best approach is not choosing one over the other, but **combining both**. Shopify CLI and the Shopify GitHub Integration serve different, complementary roles in a professional development cycle.

---

## 🔄 THE DUAL-ENGINE WORKFLOW MODEL

```mermaid
graph LR
    A[Local Codebase] -->|Real-time Sync & Preview| B[Shopify CLI Dev Server]
    A -->|Push Commits / PR Merges| C[GitHub Repository]
    C -->|Auto-Deployment Pipeline| D[Shopify Staging/Live Theme]
    D -->|Theme Customizer Settings| C
    
    style A fill:#141416,stroke:#9cce00,stroke-width:2px,color:#fff
    style B fill:#141416,stroke:#b8b5ae,stroke-width:1px,color:#fff
    style C fill:#141416,stroke:#9cce00,stroke-width:2px,color:#fff
    style D fill:#141416,stroke:#b8b5ae,stroke-width:1px,color:#fff
```

---

## 1. 💻 SHOPIFY CLI: THE DEVELOPMENT ENGINE
**Best for:** Active writing, styling, testing animations, and writing Liquid schema templates locally.

*   **How it works:** You run `shopify theme dev` inside your local directory. It launches a local server (e.g., `http://127.0.0.1:9292`) linked to a hidden development theme on your Shopify store.
*   **Pros:**
    *   **Hot-reloading:** The second you hit save on a Liquid, CSS, or JS file, it updates in the browser instantly. This is crucial for GSAP animation tuning.
    *   **Safe environment:** No risk of breaking the live store or staging theme that the client is viewing.
*   **Cons:** Not suitable for collaboration, version control, or team review.

---

## 2. 🐙 GITHUB INTEGRATION: THE DEPLOYMENT ENGINE
**Best for:** Version control, backup, client review, and handling online customizer settings.

*   **How it works:** You link a branch in your GitHub repository (e.g., `main` or `staging`) directly to a theme in the Shopify admin panel.
*   **Pros:**
    *   **Automated Deployment:** Pushing a commit to the branch immediately syncs the code to Shopify. No manual ZIP uploads.
    *   **Two-Way Syncing (Critical):** When you edit sections in the Shopify Online Customizer (uploading banner images, writing headlines), Shopify **automatically commits** those settings (`settings_data.json` and `templates/*.json`) directly back into your GitHub branch.
*   **Cons:** No hot-reloading for local code editing.

---

## 🏆 THE GOLD-STANDARD WORKFLOW

Follow this 5-step loop for a fast, conflict-free, and highly accurate development cycle:

```text
[Step 1: PULL]   --> Run 'shopify theme pull' to fetch any settings or media the client changed in the online customizer.
      ↓
[Step 2: DEV]    --> Run 'shopify theme dev' to start local server, writing Liquid, CSS (Tailwind), and JS (GSAP/Alpine).
      ↓
[Step 3: COMMIT] --> Commit clean sections, assets, and templates to your local Git branch.
      ↓
[Step 4: PUSH]   --> Push to GitHub. The GitHub integration deploys it instantly to the Shopify theme for review.
      ↓
[Step 5: REPEAT] --> Keep your code in sync.
```

### Why this is the safest way to develop:
By setting up this loop, you ensure that **you never overwrite the client's customizer inputs** (like content additions or product selections), while enjoying local speed and version backups at the same time.
