<script lang="ts">
  // The network listener settings, each saved once it passes portError: the bridge uses the default for anything else.
  import { onMount } from "svelte";
  import type { PanelClient } from "#tg/panel";
  import manifest from "../mod.json" with { type: "json" };
  import { playerUrl, portError } from "./settings.ts";

  type Port = "port" | "discovery_port" | "web_port";
  let { client }: { client: PanelClient } = $props();
  const c = manifest.config;
  let stored = $state<Record<string, string>>({});
  /** text being typed, or left refused */
  let typed = $state<Partial<Record<Port, string>>>({});
  let busy = $state(false);
  let ready = $state(false);
  let message = $state("");
  let readMessage = $state("");
  const locked = $derived(busy || !ready);

  let reads = 0;
  let active = true;
  async function read() {
    if (busy) return;
    const read = ++reads;
    try {
      const value = await client.getConfig();
      if (active && read === reads) { stored = value; ready = true; readMessage = ""; }
    } catch (error) {
      if (active && read === reads) readMessage = error instanceof Error ? error.message : String(error);
    }
  }
  onMount(() => {
    void read();
    const timer = setInterval(() => void read(), 5000);
    return () => { active = false; clearInterval(timer); };
  });

  const value = (k: Port) => typed[k] ?? stored[k] ?? c[k].default;
  const discovery = $derived((stored.discovery ?? (c.discovery.default ? "1" : "0")) !== "0");
  const web = $derived((stored.web ?? (c.web.default ? "1" : "0")) !== "0");
  const webUrl = $derived(playerUrl("<address>", portError(value("web_port")) ? Number(c.web_port.default) : Number(value("web_port"))));

  async function save(k: string, v: string) {
    busy = true;
    message = "";
    ++reads;
    try {
      await client.setConfig({ [k]: v });
      if (active) stored = { ...stored, [k]: v };
    } catch (error) {
      if (active) message = error instanceof Error ? error.message : String(error);
      throw error;
    } finally {
      if (active) { busy = false; void read(); }
    }
  }
  function left(k: Port, v: string) {
    typed[k] = v;
    if (portError(v)) return;
    void save(k, v).then(() => { if (typed[k] === v) delete typed[k]; }, () => {});
  }
</script>

<div class="stack tight listeners">
  {#each [["port", c.port], ["discovery_port", c.discovery_port]] as const as [k, f] (k)}
    {@const error = typed[k] !== undefined ? portError(typed[k]!) : null}
    <label class="small">{f.label}
      <input id="screencast-{k}" type="text" inputmode="numeric" value={value(k)} disabled={locked} aria-invalid={!!error}
        oninput={(e) => { typed[k] = e.currentTarget.value; }} onchange={(e) => left(k, e.currentTarget.value)} />
      {#if error}<span class="err">Not saved: {error}.</span>{:else}<span class="muted">{f.help}</span>{/if}
    </label>
  {/each}
  <label class="small check"><input type="checkbox" checked={discovery} disabled={locked}
    onchange={(e) => {
      const box = e.currentTarget;
      // a refused write leaves `stored` as it was, and Svelte does not reassign an unchanged `checked`
      void save("discovery", box.checked ? "1" : "0").then(() => { box.checked = discovery; }, () => { box.checked = discovery; });
    }} /> {c.discovery.label}</label>
  <span class="small muted">{c.discovery.help}</span>
  <label class="small check"><input type="checkbox" checked={web} disabled={locked}
    onchange={(e) => {
      const box = e.currentTarget;
      void save("web", box.checked ? "1" : "0").then(() => { box.checked = web; }, () => { box.checked = web; });
    }} /> {c.web.label}</label>
  <span class="small muted">
    {#if web}With Network and Screen Cast on, open <span class="mono">{webUrl}</span> in a browser on the same network: the
      goggles' address is in the Network panel, and on the goggles' Screen Cast page while it runs. {c.web.help}{:else}{c.web.help}{/if}
  </span>
  {#if web}
    {@const error = typed.web_port !== undefined ? portError(typed.web_port!) : null}
    <label class="small">{c.web_port.label}
      <input id="screencast-web_port" type="text" inputmode="numeric" value={value("web_port")} disabled={locked} aria-invalid={!!error}
        oninput={(e) => { typed.web_port = e.currentTarget.value; }} onchange={(e) => left("web_port", e.currentTarget.value)} />
      {#if error}<span class="err">Not saved: {error}.</span>{:else}<span class="muted">{c.web_port.help}</span>{/if}
    </label>
  {/if}
  {#if readMessage}<p role="alert">{readMessage}</p>{/if}
  {#if message}<p role="alert">{message}</p>{/if}
</div>

<style>
  .listeners label { display: flex; flex-direction: column; gap: 4px; }
  .listeners label.check { flex-direction: row; align-items: center; }
  .err { color: var(--bad); }
</style>
