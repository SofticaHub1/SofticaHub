<!DOCTYPE html>
<html lang="en" class="bg-slate-50">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Docs — Documentation Portal</title>
</head>
<body class="min-h-screen bg-slate-50 text-slate-700 font-sans antialiased">

  <!-- Sticky Top Bar -->
  <header class="sticky top-0 z-40 border-b border-slate-200 bg-white/80 backdrop-blur">
    <div class="mx-auto flex h-16 max-w-7xl items-center gap-4 px-4 sm:px-6 lg:px-8">
      <!-- Logo -->
      <a href="#" class="flex items-center gap-2 shrink-0">
        <span class="flex h-8 w-8 items-center justify-center rounded-lg bg-teal-600 text-white font-bold">D</span>
        <span class="hidden text-lg font-semibold text-slate-900 sm:block">DocsPortal</span>
      </a>

      <!-- Search -->
      <div class="relative flex-1 max-w-xl">
        <label for="search" class="sr-only">Search documentation</label>
        <span class="pointer-events-none absolute inset-y-0 left-3 flex items-center text-slate-400" aria-hidden="true">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"></circle><path d="m21 21-4.3-4.3"></path></svg>
        </span>
        <input
          id="search"
          type="search"
          placeholder="Search the docs…"
          class="w-full rounded-lg border border-slate-200 bg-slate-50 py-2 pl-10 pr-16 text-sm text-slate-700 placeholder:text-slate-400 focus:border-teal-500 focus:bg-white focus:outline-none focus:ring-2 focus:ring-teal-500/20"
        />
        <kbd class="pointer-events-none absolute inset-y-0 right-3 my-auto hidden h-6 items-center rounded border border-slate-200 bg-white px-1.5 text-xs font-medium text-slate-400 sm:flex">⌘K</kbd>
      </div>

      <!-- Right actions -->
      <nav class="ml-auto flex items-center gap-1 sm:gap-2">
        <a href="#" class="hidden rounded-lg px-3 py-2 text-sm font-medium text-slate-600 hover:bg-slate-100 hover:text-slate-900 md:block">Support</a>
        <a href="#" class="rounded-lg bg-slate-900 px-3 py-2 text-sm font-medium text-white hover:bg-slate-700">GitHub</a>
      </nav>
    </div>
  </header>

  <div class="mx-auto flex max-w-7xl px-4 sm:px-6 lg:px-8">

    <!-- Sidebar -->
    <aside class="hidden w-64 shrink-0 border-r border-slate-200 py-8 pr-6 lg:block">
      <nav class="sticky top-24 space-y-8" aria-label="Documentation navigation">

        <div>
          <h3 class="mb-2 px-3 text-xs font-semibold uppercase tracking-wider text-slate-400">Getting Started</h3>
          <ul class="space-y-0.5">
            <li><a href="#introduction" class="block rounded-lg bg-teal-50 px-3 py-2 text-sm font-medium text-teal-700">Introduction</a></li>
            <li><a href="#installation" class="block rounded-lg px-3 py-2 text-sm text-slate-600 hover:bg-slate-100 hover:text-slate-900">Installation</a></li>
            <li><a href="#quickstart" class="block rounded-lg px-3 py-2 text-sm text-slate-600 hover:bg-slate-100 hover:text-slate-900">Quick Start</a></li>
          </ul>
        </div>

        <div>
          <h3 class="mb-2 px-3 text-xs font-semibold uppercase tracking-wider text-slate-400">Core Concepts</h3>
          <ul class="space-y-0.5">
            <li><a href="#" class="block rounded-lg px-3 py-2 text-sm text-slate-600 hover:bg-slate-100 hover:text-slate-900">Architecture</a></li>
            <li><a href="#" class="block rounded-lg px-3 py-2 text-sm text-slate-600 hover:bg-slate-100 hover:text-slate-900">Configuration</a></li>
            <li><a href="#" class="block rounded-lg px-3 py-2 text-sm text-slate-600 hover:bg-slate-100 hover:text-slate-900">Routing</a></li>
            <li><a href="#" class="block rounded-lg px-3 py-2 text-sm text-slate-600 hover:bg-slate-100 hover:text-slate-900">Data Fetching</a></li>
          </ul>
        </div>

        <div>
          <h3 class="mb-2 px-3 text-xs font-semibold uppercase tracking-wider text-slate-400">API Reference</h3>
          <ul class="space-y-0.5">
            <li><a href="#" class="block rounded-lg px-3 py-2 text-sm text-slate-600 hover:bg-slate-100 hover:text-slate-900">CLI Commands</a></li>
            <li><a href="#" class="block rounded-lg px-3 py-2 text-sm text-slate-600 hover:bg-slate-100 hover:text-slate-900">REST API</a></li>
            <li><a href="#" class="block rounded-lg px-3 py-2 text-sm text-slate-600 hover:bg-slate-100 hover:text-slate-900">Webhooks</a></li>
          </ul>
        </div>

      </nav>
    </aside>

    <!-- Main Article -->
    <main class="min-w-0 flex-1 py-8 lg:px-10">
      <article class="mx-auto max-w-3xl">

        <!-- Breadcrumb -->
        <nav class="mb-6 flex items-center gap-2 text-sm text-slate-400" aria-label="Breadcrumb">
          <a href="#" class="hover:text-slate-600">Docs</a>
          <span aria-hidden="true">/</span>
          <a href="#" class="hover:text-slate-600">Getting Started</a>
          <span aria-hidden="true">/</span>
          <span class="text-slate-600">Introduction</span>
        </nav>

        <header class="mb-10 border-b border-slate-200 pb-8">
          <p class="mb-3 text-sm font-semibold uppercase tracking-wider text-teal-600">Getting Started</p>
          <h1 id="introduction" class="text-pretty text-4xl font-bold tracking-tight text-slate-900 sm:text-5xl">Introduction</h1>
          <p class="mt-4 text-lg leading-relaxed text-slate-500">Everything you need to know to get up and running with the platform, from first install to production deployment.</p>
        </header>

        <div class="space-y-6 text-base leading-7">
          <p>Welcome to the documentation. This portal walks you through the fundamentals of building, configuring, and deploying your applications. Whether you're a first-time user or an experienced developer, you'll find clear guidance and practical examples throughout.</p>

          <h2 id="installation" class="scroll-mt-24 pt-6 text-2xl font-semibold tracking-tight text-slate-900">Installation</h2>
          <p>Get started by installing the package with your preferred package manager. The command below adds the core library and its peer dependencies to your project.</p>

          <div class="overflow-hidden rounded-xl border border-slate-200 bg-slate-900">
            <div class="flex items-center gap-1.5 border-b border-slate-700 px-4 py-3">
              <span class="h-3 w-3 rounded-full bg-red-400"></span>
              <span class="h-3 w-3 rounded-full bg-amber-400"></span>
              <span class="h-3 w-3 rounded-full bg-green-400"></span>
              <span class="ml-2 text-xs text-slate-400">terminal</span>
            </div>
            <pre class="overflow-x-auto p-4 text-sm leading-6 text-slate-100"><code>npm install @docs/core
npm run dev</code></pre>
          </div>

          <h2 id="quickstart" class="scroll-mt-24 pt-6 text-2xl font-semibold tracking-tight text-slate-900">Quick Start</h2>
          <p>Once installed, you can create your first configuration. Inline code such as <code class="rounded bg-slate-100 px-1.5 py-0.5 font-mono text-sm text-teal-700">config.json</code> is rendered distinctly so it's easy to spot within a paragraph.</p>

          <blockquote class="border-l-4 border-teal-500 bg-teal-50/50 py-3 pl-5 pr-4 text-slate-600">
            <p class="italic">Tip: Keep your configuration under version control so changes are traceable across your team.</p>
          </blockquote>

          <h3 class="pt-4 text-xl font-semibold tracking-tight text-slate-900">Key Features</h3>
          <ul class="list-disc space-y-2 pl-6 marker:text-teal-500">
            <li>Zero-config setup with sensible defaults out of the box.</li>
            <li>Fully typed API surface for a great developer experience.</li>
            <li>Built-in support for server rendering and static generation.</li>
            <li>Extensible plugin system for custom workflows.</li>
          </ul>

          <p>When you're ready, continue to the <a href="#" class="font-medium text-teal-600 underline decoration-teal-300 underline-offset-2 hover:text-teal-700">Core Concepts</a> section to dive deeper into how everything fits together.</p>
        </div>

        <!-- Pager -->
        <nav class="mt-12 flex items-center justify-between border-t border-slate-200 pt-6" aria-label="Pagination">
          <a href="#" class="group flex flex-col rounded-lg border border-slate-200 px-4 py-3 hover:border-teal-300 hover:bg-teal-50/40">
            <span class="text-xs text-slate-400">Previous</span>
            <span class="text-sm font-medium text-slate-700 group-hover:text-teal-700">Overview</span>
          </a>
          <a href="#installation" class="group flex flex-col rounded-lg border border-slate-200 px-4 py-3 text-right hover:border-teal-300 hover:bg-teal-50/40">
            <span class="text-xs text-slate-400">Next</span>
            <span class="text-sm font-medium text-slate-700 group-hover:text-teal-700">Installation</span>
          </a>
        </nav>
      </article>
    </main>

    <!-- On this page (TOC) -->
    <aside class="hidden w-56 shrink-0 py-8 pl-8 xl:block">
      <nav class="sticky top-24" aria-label="On this page">
        <h3 class="mb-3 text-xs font-semibold uppercase tracking-wider text-slate-400">On this page</h3>
        <ul class="space-y-2 border-l border-slate-200 text-sm">
          <li><a href="#introduction" class="-ml-px block border-l-2 border-teal-500 pl-3 font-medium text-teal-600">Introduction</a></li>
          <li><a href="#installation" class="-ml-px block border-l-2 border-transparent pl-3 text-slate-500 hover:border-slate-300 hover:text-slate-700">Installation</a></li>
          <li><a href="#quickstart" class="-ml-px block border-l-2 border-transparent pl-3 text-slate-500 hover:border-slate-300 hover:text-slate-700">Quick Start</a></li>
        </ul>
      </nav>
    </aside>

  </div>
</body>
</html>
