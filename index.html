import { createFileRoute } from "@tanstack/react-router";
import { useMemo, useRef, useState, type FormEvent } from "react";
import { Bar, BarChart, CartesianGrid, Legend, ResponsiveContainer, Tooltip, XAxis, YAxis } from "recharts";
import { Download, Flame, Gauge, Plus, Sun, Thermometer, Trash2, Upload, Zap } from "lucide-react";
import { toast } from "sonner";
import { dariCsv, hitungData, keCsv, ringkasan, type DataUkur, type InputUkur } from "@/lib/solar";

export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: "ENERSA — Perhitungan & Analisis Efisiensi Panel Surya" },
      { name: "description", content: "ENERSA (Energi Surya Analisis): hitung efisiensi panel surya, koreksi suhu STC 25°C, Performance Ratio, dan analisis terma-elektrik. Ekspor & impor CSV." },
      { property: "og:title", content: "ENERSA — Energi Surya Analisis" },
      { property: "og:description", content: "Alat praktikum & laporan efisiensi solar PV untuk mahasiswa teknik." },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: Index,
});

const fmt = (x: number, d = 2) => x.toFixed(d);
const kosong = { waktu: "", tempSekitar: "", tempPanel: "", iradiasi: "", tegangan: "", arus: "" };
const inputCls =
  "w-full rounded-lg border border-input bg-background/60 px-3 py-2 font-mono text-sm outline-hidden focus:border-primary focus:ring-2 focus:ring-ring/40";

function Index() {
  const [jenis, setJenis] = useState("Monocrystalline");
  const [luas, setLuas] = useState("1.5");
  const [data, setData] = useState<DataUkur[]>([]);
  const [form, setForm] = useState(kosong);
  const fileRef = useRef<HTMLInputElement>(null);
  const luasNum = parseFloat(luas.replace(",", ".")) || 0;
  const r = useMemo(() => ringkasan(data), [data]);

  const ubahLuas = (v: string) => {
    setLuas(v);
    const l = parseFloat(v.replace(",", "."));
    if (l > 0) setData((ds) => ds.map((d) => hitungData(d.no, d, l)));
  };

  const tambah = (e: FormEvent) => {
    e.preventDefault();
    if (luasNum <= 0) { toast.error("Luas panel harus lebih besar dari 0."); return; }
    const n = (s: string) => parseFloat(s.replace(",", "."));
    const i: InputUkur = {
      waktu: form.waktu.trim() || "-",
      tempSekitar: n(form.tempSekitar),
      tempPanel: n(form.tempPanel),
      iradiasi: n(form.iradiasi),
      tegangan: n(form.tegangan),
      arus: n(form.arus),
    };
    if ([i.tempSekitar, i.tempPanel, i.iradiasi, i.tegangan, i.arus].some((x) => Number.isNaN(x)))
      { toast.error("Semua kolom harus berupa angka."); return; }
    if (i.iradiasi <= 0) { toast.error("Iradiasi harus lebih besar dari 0."); return; }
    if (i.tegangan < 0 || i.arus < 0) { toast.error("Tegangan dan arus tidak boleh negatif."); return; }
    const d = hitungData(data.length + 1, i, luasNum);
    setData([...data, d]);
    setForm(kosong);
    if (d.efisiensi > 100) toast.warning("Efisiensi > 100%. Periksa iradiasi, luas panel, tegangan, dan arus.");
    else if (d.tempPanel > 25)
      toast.info(`Suhu panel ${fmt(d.tempPanel, 1)}°C: efisiensi turun ${fmt(d.efisiensiSTC - d.efisiensi)} % poin dibanding STC.`);
    else toast.success(`Data #${d.no} tersimpan — η = ${fmt(d.efisiensi)} %`);
  };

  const ekspor = () => {
    if (!data.length) { toast.error("Belum ada data untuk diekspor."); return; }
    const blob = new Blob([keCsv(data, jenis, luasNum)], { type: "text/csv" });
    const a = document.createElement("a");
    a.href = URL.createObjectURL(blob);
    a.download = "ENERSA_Efisiensi_SolarPV.csv";
    a.click();
    URL.revokeObjectURL(a.href);
  };

  const impor = async (file: File) => {
    const res = dariCsv(await file.text());
    setJenis(res.jenis);
    setLuas(String(res.luas));
    setData(res.data);
    toast.success(`Berhasil mengimpor ${res.data.length} data dari ${file.name}`);
  };

  const fields: { k: keyof typeof kosong; label: string; unit: string; ph: string }[] = [
    { k: "waktu", label: "Waktu pengamatan", unit: "", ph: "10:15" },
    { k: "tempSekitar", label: "Temperatur sekitar", unit: "°C", ph: "32" },
    { k: "tempPanel", label: "Temperatur panel", unit: "°C", ph: "45" },
    { k: "iradiasi", label: "Iradiasi matahari R", unit: "W/m²", ph: "850" },
    { k: "tegangan", label: "Tegangan Voc", unit: "V", ph: "21.5" },
    { k: "arus", label: "Arus Isc", unit: "A", ph: "8.2" },
  ];

  return (
    <div className="min-h-screen bg-meadow font-sans">
      {/* Header */}
      <header className="relative overflow-hidden border-b border-deep-foreground/15 bg-deep text-deep-foreground">
        <div className="pointer-events-none absolute -top-40 right-[-8rem] size-[28rem] rounded-full bg-leaf opacity-30 blur-3xl" />
        <div className="mx-auto max-w-7xl px-6 py-14">
          <div className="flex flex-wrap items-center gap-3">
            <span className="grid size-11 shrink-0 place-items-center rounded-xl bg-primary-glow text-deep shadow-soft">
              <Sun className="size-6 animate-spin-slow" />
            </span>
            <div>
              <div className="text-2xl font-bold tracking-[0.22em]">ENERSA</div>
              <div className="text-[11px] uppercase tracking-[0.32em] text-primary-glow">Energi Surya Analisis</div>
            </div>
          </div>
          <h1 className="mt-6 max-w-4xl text-4xl font-bold leading-tight tracking-tight md:text-6xl">
            Perhitungan & Analisis <span className="text-leaf">Efisiensi Panel Surya</span>
          </h1>
          <p className="mt-4 max-w-2xl text-lg text-deep-foreground/80">
            Fitur yang memudahkan praktek, laporan, dan data anda — koreksi suhu STC 25°C, Performance Ratio,
            analisis terma-elektrik, serta ekspor & impor CSV.
          </p>
          <div className="mt-6 flex flex-wrap gap-2 text-xs">
            <span className="rounded-full border border-primary-glow/50 bg-primary-glow/15 px-3 py-1 text-primary-glow">● Siap mengambil data pengamatan lapangan</span>
            <span className="rounded-full border border-deep-foreground/25 bg-deep-foreground/10 px-3 py-1 text-deep-foreground/85">Untuk mahasiswa teknik seluruh Indonesia</span>
          </div>
        </div>
      </header>

      <main className="mx-auto grid max-w-7xl gap-6 px-6 py-10 lg:grid-cols-[360px_minmax(0,1fr)]">
        {/* Sidebar */}
        <aside className="space-y-6">
          <section className="rounded-2xl border border-border bg-card p-5">
            <h2 className="mb-4 font-semibold">Spesifikasi Panel</h2>
            <label className="mb-1 block text-xs text-muted-foreground" htmlFor="jenis">Jenis panel surya</label>
            <input id="jenis" className={inputCls} value={jenis} onChange={(e) => setJenis(e.target.value)} />
            <label className="mb-1 mt-3 block text-xs text-muted-foreground" htmlFor="luas">Luas permukaan panel (m²)</label>
            <input id="luas" inputMode="decimal" className={inputCls} value={luas} onChange={(e) => ubahLuas(e.target.value)} />
          </section>

          <form onSubmit={tambah} className="rounded-2xl border border-border bg-card p-5">
            <h2 className="mb-4 font-semibold">Tambah Data Pengukuran</h2>
            <div className="grid grid-cols-2 gap-3">
              {fields.map((f) => (
                <div key={f.k} className={f.k === "waktu" ? "col-span-2" : ""}>
                  <label htmlFor={f.k} className="mb-1 block text-xs text-muted-foreground">
                    {f.label} {f.unit && <span className="text-primary">({f.unit})</span>}
                  </label>
                  <input id={f.k} required={f.k !== "waktu"} inputMode={f.k === "waktu" ? "text" : "decimal"}
                    placeholder={f.ph} className={inputCls} value={form[f.k]}
                    onChange={(e) => setForm({ ...form, [f.k]: e.target.value })} />
                </div>
              ))}
            </div>
            <button type="submit" className="mt-5 inline-flex w-full items-center justify-center gap-2 rounded-lg bg-primary px-4 py-2.5 font-semibold text-primary-foreground shadow-soft transition hover:opacity-90">
              <Plus className="size-4" /> Hitung & Simpan
            </button>
          </form>

          <section className="rounded-2xl border border-border bg-card p-5">
            <h2 className="mb-4 font-semibold">Kelola Data</h2>
            <div className="grid gap-2">
              <button onClick={ekspor} className="inline-flex items-center gap-2 rounded-lg border border-border px-3 py-2 text-sm hover:bg-secondary"><Download className="size-4 text-accent" /> Ekspor ke CSV</button>
              <button onClick={() => fileRef.current?.click()} className="inline-flex items-center gap-2 rounded-lg border border-border px-3 py-2 text-sm hover:bg-secondary"><Upload className="size-4 text-accent" /> Impor dari CSV</button>
              <input ref={fileRef} type="file" accept=".csv,text/csv" className="hidden"
                onChange={(e) => { const f = e.target.files?.[0]; if (f) void impor(f); e.target.value = ""; }} />
              <button disabled={!data.length} onClick={() => { setData(data.slice(0, -1)); toast("Data terakhir dihapus."); }}
                className="inline-flex items-center gap-2 rounded-lg border border-border px-3 py-2 text-sm hover:bg-secondary disabled:opacity-40"><Trash2 className="size-4 text-destructive" /> Hapus data terakhir</button>
            </div>
          </section>

          <section className="rounded-2xl border border-border bg-card/60 p-5 font-mono text-xs leading-6 text-muted-foreground">
            <div className="mb-2 font-sans text-sm font-semibold text-foreground">Rumus</div>
            Po = Isc × Voc<br />Pi = R × A<br />η = Po / Pi × 100%<br />
            P<sub>STC</sub> = Po / (1 + γ(T − 25)), γ = −0.4%/°C<br />PR = Po / ((R/1000) × A × 1000 × 15%)
          </section>
        </aside>

        {/* Konten */}
        <div className="min-w-0 space-y-6">
          <div className="grid grid-cols-2 gap-4 xl:grid-cols-4">
            <Stat icon={<Zap />} label="Rata-rata Efisiensi" value={r ? `${fmt(r.avgEta)} %` : "—"} />
            <Stat icon={<Sun />} label="Efisiensi STC (25°C)" value={r ? `${fmt(r.avgEtaSTC)} %` : "—"} />
            <Stat icon={<Gauge />} label="Performance Ratio" value={r ? `${fmt(r.avgPR)} %` : "—"} />
            <Stat icon={<Thermometer />} label="Rata-rata Suhu Panel" value={r ? `${fmt(r.avgTemp)} °C` : "—"} />
          </div>

          {r && (
            <div className="grid gap-4 md:grid-cols-2">
              <div className="rounded-2xl border border-primary/40 bg-primary/10 p-5">
                <div className="text-xs uppercase tracking-wider text-primary">Efisiensi Puncak</div>
                <div className="mt-1 text-3xl font-bold">{fmt(r.terbaik.efisiensi)} %</div>
                <div className="mt-1 text-sm text-muted-foreground">pukul {r.terbaik.waktu} pada suhu {fmt(r.terbaik.tempPanel)} °C</div>
              </div>
              <div className="rounded-2xl border border-destructive/40 bg-destructive/10 p-5">
                <div className="flex items-center gap-1 text-xs uppercase tracking-wider text-destructive"><Flame className="size-3.5" /> Estimasi Thermal Losses</div>
                <div className="mt-1 text-3xl font-bold">{fmt(r.rugiSuhu)} % poin</div>
                <div className="mt-1 text-sm text-muted-foreground">efisiensi hilang akibat efek pemanasan panel</div>
              </div>
            </div>
          )}

          <section className="rounded-2xl border border-border bg-card p-5">
            <h2 className="font-semibold">Grafik Efisiensi terhadap Waktu</h2>
            <p className="mb-4 text-sm text-muted-foreground">Aktual vs ter-koreksi STC 25°C</p>
            {data.length ? (
              <div className="h-72">
                <ResponsiveContainer width="100%" height="100%">
                  <BarChart data={data.map((d) => ({ waktu: d.waktu, Aktual: +fmt(d.efisiensi), STC: +fmt(d.efisiensiSTC) }))}>
                    <CartesianGrid stroke="var(--border)" strokeDasharray="3 3" />
                    <XAxis dataKey="waktu" stroke="var(--muted-foreground)" fontSize={12} />
                    <YAxis stroke="var(--muted-foreground)" fontSize={12} unit="%" />
                    <Tooltip contentStyle={{ background: "var(--popover)", border: "1px solid var(--border)", borderRadius: 8 }} cursor={{ fill: "var(--muted)" }} />
                    <Legend />
                    <Bar dataKey="Aktual" fill="var(--chart-1)" radius={[6, 6, 0, 0]} isAnimationActive={false} />
                    <Bar dataKey="STC" fill="var(--chart-2)" radius={[6, 6, 0, 0]} isAnimationActive={false} />
                  </BarChart>
                </ResponsiveContainer>
              </div>
            ) : <Empty />}
          </section>

          <section className="rounded-2xl border border-border bg-card p-5">
            <div className="mb-4 flex flex-wrap items-baseline justify-between gap-2">
              <h2 className="font-semibold">Tabel Pengamatan Komprehensif</h2>
              <span className="text-sm text-muted-foreground">Jenis: {jenis || "-"} · Luas: {luas} m²</span>
            </div>
            {data.length ? (
              <div className="overflow-x-auto">
                <table className="w-full whitespace-nowrap font-mono text-sm">
                  <thead className="text-left text-xs text-muted-foreground">
                    <tr className="border-b border-border">
                      {["No", "Waktu", "T.Sek °C", "T.Pan °C", "Irad W/m²", "Voc V", "Isc A", "Po W", "Pi W", "η %", "η STC %", "PR %"].map((h) => (
                        <th key={h} className="px-2 py-2 font-medium">{h}</th>
                      ))}
                    </tr>
                  </thead>
                  <tbody>
                    {data.map((d) => (
                      <tr key={d.no} className="border-b border-border/50 hover:bg-secondary/50">
                        <td className="px-2 py-2">{d.no}</td><td className="px-2">{d.waktu}</td>
                        <td className="px-2">{fmt(d.tempSekitar, 1)}</td><td className="px-2">{fmt(d.tempPanel, 1)}</td>
                        <td className="px-2">{fmt(d.iradiasi, 1)}</td><td className="px-2">{fmt(d.tegangan)}</td>
                        <td className="px-2">{fmt(d.arus)}</td><td className="px-2">{fmt(d.dayaOutput)}</td>
                        <td className="px-2">{fmt(d.dayaInput)}</td>
                        <td className="px-2 font-semibold text-primary">{fmt(d.efisiensi)}</td>
                        <td className="px-2 text-accent">{fmt(d.efisiensiSTC)}</td><td className="px-2">{fmt(d.performanceRatio, 1)}</td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            ) : <Empty />}
          </section>
        </div>
      </main>
      <footer className="border-t border-border py-6 text-center text-sm text-muted-foreground">
        ENERSA — Energi Surya Analisis · Projek Dasprog Efisiensi Panel Surya
      </footer>
    </div>
  );
}

function Stat({ icon, label, value }: { icon: React.ReactNode; label: string; value: string }) {
  return (
    <div className="rounded-2xl border border-border bg-card p-4">
      <div className="flex items-center gap-2 text-xs text-muted-foreground [&_svg]:size-4 [&_svg]:text-primary">{icon}{label}</div>
      <div className="mt-2 text-2xl font-bold">{value}</div>
    </div>
  );
}

function Empty() {
  return (
    <div className="grid place-items-center rounded-xl border border-dashed border-border py-12 text-center text-sm text-muted-foreground">
      <Sun className="mb-2 size-8 text-primary/60" />
      Belum ada data pengukuran. Tambahkan data di panel kiri atau impor file CSV.
    </div>
  );
}
