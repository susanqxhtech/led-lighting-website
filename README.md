import Link from 'next/link';
export const metadata = { title: 'About Qunxinghui | Shenzhen LED Lighting Partner', description: 'Learn about Qunxinghui, an export-led LED lighting trading company in Shenzhen.' };
export default function About(){return <main className="min-h-screen bg-ink text-white"><header className="flex items-center justify-between px-6 py-5 lg:px-10"><Link href="/" className="text-xl font-black tracking-[-.08em]">QXH<span className="text-lime">/</span></Link><Link href="/#contact" className="text-xs font-bold uppercase tracking-[.14em]">Contact us ↗</Link></header><section className="mx-auto max-w-[1440px] px-6 py-20 lg:px-10 lg:py-32"><p className="text-xs font-bold tracking-[.16em] text-lime">/ ABOUT QUNXINGHUI</p><h1 className="mt-5 max-w-5xl text-5xl font-bold leading-[.93] tracking-[-.065em] lg:text-8xl">A sharp supply partner for a brighter global market.</h1><div className="mt-20 grid gap-10 border-t border-white/20 pt-8 lg:grid-cols-2"><p className="text-2xl font-bold leading-[1.12] tracking-[-.04em]">Qunxinghui (Shenzhen) Technology Co., LTD. connects market-ready LED lighting with importers, distributors and wholesalers worldwide.</p><p className="max-w-xl text-base leading-7 text-white/65">Based in Shenzhen, we combine sourcing, product development, quality control and export coordination in one responsive team. We build long-term supply relationships across North and South America, Europe, Africa, the Middle East and Australia.</p></div></section></main>}
@tailwind base;
@tailwind components;
@tailwind utilities;

* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body { margin: 0; color: #101518; background: #f2f3ee; font-family: Arial, Helvetica, sans-serif; }
::selection { color: #101518; background: #d5ff36; }
.grid-lines { background-image: linear-gradient(rgba(16,21,24,.08) 1px, transparent 1px), linear-gradient(90deg, rgba(16,21,24,.08) 1px, transparent 1px); background-size: 40px 40px; }
.vertical-label { writing-mode: vertical-rl; transform: rotate(180deg); }
import type { Metadata } from 'next';
import './globals.css';

export const metadata: Metadata = {
  title: 'Qunxinghui | LED Lighting Supply Partner',
  description: 'Shenzhen LED lighting manufacturer and trading partner for global importers, distributors and wholesalers.',
  keywords: 'LED lighting supplier, Christmas lights, decorative lighting, OEM ODM, Shenzhen lighting',
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return <html lang="en"><body>{children}</body></html>;
}
import Link from 'next/link';
export const metadata = { title: 'OEM & ODM LED Lighting | Qunxinghui', description: 'OEM and ODM LED lighting development, quality control and export coordination from Shenzhen.' };
export default function OEM(){return <main className="min-h-screen bg-lime"><header className="flex items-center justify-between px-6 py-5 lg:px-10"><Link href="/" className="text-xl font-black tracking-[-.08em]">QXH<span>/</span></Link><Link href="/#contact" className="text-xs font-bold uppercase tracking-[.14em]">Start a project ↗</Link></header><section className="mx-auto max-w-[1440px] px-6 py-20 lg:px-10 lg:py-32"><p className="text-xs font-bold tracking-[.16em]">/ OEM / ODM</p><h1 className="mt-5 max-w-5xl text-5xl font-bold leading-[.93] tracking-[-.065em] lg:text-8xl">Your market insight, made into a lighting line.</h1><div className="mt-20 grid gap-px bg-ink border border-ink md:grid-cols-3">{[['01','Brief & concept','We align product direction, commercial target and package requirements.'],['02','Sampling & quality','We manage sampling, specification confirmation and inspection checkpoints.'],['03','Production & export','We coordinate production and shipment for reliable delivery.']].map(x=><div key={x[0]} className="min-h-60 bg-mist p-6"><b className="text-sm">{x[0]}</b><h2 className="mt-16 text-2xl font-bold tracking-[-.04em]">{x[1]}</h2><p className="mt-3 text-sm leading-6 text-steel">{x[2]}</p></div>)}</div></section></main>}
'use client';

import Image from 'next/image';
import { FormEvent, useState } from 'react';

const copy = {
  EN: { nav: ['Products', 'Capabilities', 'About us', 'Contact'], eyebrow: 'LED LIGHTING / SHENZHEN, CHINA', hero: 'Lighting that\nmoves business\nforward.', intro: 'A dependable LED lighting partner for brands and distributors who value smart design, transparent delivery and product consistency.', cta: 'Explore products', contact: 'Start a project', stat: 'years of export expertise', product: 'Product systems', systems: 'Built for every season, space and sales channel.', view: 'View catalog', proof: 'Designed for global shelves.', proofText: 'From a first design brief to container loading, our teams bring commercial thinking to every detail.', oem: 'OEM / ODM, without the friction.', oemText: 'Turn a market idea into a shelf-ready lighting range with an agile Shenzhen supply team.', consult: 'Talk to an expert', footer: 'Bright ideas. Built to travel.', formTitle: 'Let’s build your next lighting line.', send: 'Send enquiry', success: 'Thank you — our export team will be in touch shortly.' },
  ES: { nav: ['Productos', 'Capacidades', 'Nosotros', 'Contacto'], eyebrow: 'ILUMINACIÓN LED / SHENZHEN, CHINA', hero: 'Iluminación que\nhace avanzar\nsu negocio.', intro: 'Un socio fiable de iluminación LED para marcas y distribuidores que valoran diseño inteligente, entregas claras y calidad constante.', cta: 'Ver productos', contact: 'Iniciar proyecto', stat: 'años de experiencia exportadora', product: 'Sistemas de producto', systems: 'Para cada temporada, espacio y canal de venta.', view: 'Ver catálogo', proof: 'Diseñado para estantes globales.', proofText: 'Desde el primer diseño hasta la carga del contenedor, nuestro equipo aporta visión comercial a cada detalle.', oem: 'OEM / ODM, sin fricción.', oemText: 'Convierta una idea de mercado en una línea de iluminación lista para vender con un equipo ágil en Shenzhen.', consult: 'Hablar con un experto', footer: 'Ideas brillantes. Hechas para viajar.', formTitle: 'Construyamos su próxima línea de iluminación.', send: 'Enviar consulta', success: 'Gracias — nuestro equipo de exportación se pondrá en contacto pronto.' },
  PT: { nav: ['Produtos', 'Capacidades', 'Sobre nós', 'Contato'], eyebrow: 'ILUMINAÇÃO LED / SHENZHEN, CHINA', hero: 'Iluminação que\nimpulsiona\nnegócios.', intro: 'Um parceiro confiável de iluminação LED para marcas e distribuidores que valorizam design inteligente, entrega transparente e consistência.', cta: 'Explorar produtos', contact: 'Iniciar projeto', stat: 'anos de experiência em exportação', product: 'Sistemas de produtos', systems: 'Para cada estação, espaço e canal de vendas.', view: 'Ver catálogo', proof: 'Feito para prateleiras globais.', proofText: 'Do primeiro briefing à carga do contêiner, nossa equipe traz visão comercial para cada detalhe.', oem: 'OEM / ODM, sem atrito.', oemText: 'Transforme uma ideia de mercado em uma linha pronta para venda com uma equipe ágil em Shenzhen.', consult: 'Falar com especialista', footer: 'Ideias brilhantes. Feitas para viajar.', formTitle: 'Vamos criar sua próxima linha de iluminação.', send: 'Enviar consulta', success: 'Obrigado — nossa equipe de exportação entrará em contato em breve.' }
};

const products = [
  { n: '01', title: 'Christmas\nlights', type: 'SEASONAL COLLECTION', image: 'https://images.unsplash.com/photo-1512389142860-9c449e58a543?auto=format&fit=crop&w=1000&q=85' },
  { n: '02', title: 'Decorative\nlighting', type: 'AMBIENT SYSTEMS', image: 'https://images.unsplash.com/photo-1513506003901-1e6a229e2d15?auto=format&fit=crop&w=1000&q=85' },
  { n: '03', title: 'Outdoor\nlighting', type: 'BUILT FOR WEATHER', image: 'https://images.unsplash.com/photo-1520483601560-389dff434fdf?auto=format&fit=crop&w=1000&q=85' },
  { n: '04', title: 'Indoor\nlighting', type: 'EVERYDAY ESSENTIALS', image: 'https://images.unsplash.com/photo-1540932239986-30128078f3c5?auto=format&fit=crop&w=1000&q=85' },
];

export default function Home() {
  const [lang, setLang] = useState<keyof typeof copy>('EN');
  const [menu, setMenu] = useState(false);
  const [sent, setSent] = useState(false);
  const t = copy[lang];
  const submit = (e: FormEvent) => { e.preventDefault(); setSent(true); };
  return <main>
    <header className="absolute z-20 w-full border-b border-white/20 text-white">
      <div className="mx-auto flex max-w-[1440px] items-center justify-between px-6 py-5 lg:px-10">
        <a href="#top" className="text-xl font-black tracking-[-.08em]">QXH<span className="text-lime">/</span></a>
        <nav className="hidden gap-8 text-xs font-bold uppercase tracking-[.14em] md:flex">{t.nav.map((x, i) => <a key={x} href={['/products','/oem','/about','#contact'][i]} className="hover:text-lime">{x}</a>)}</nav>
        <div className="flex items-center gap-4"><div className="hidden gap-2 text-[10px] font-bold sm:flex">{Object.keys(copy).map((l) => <button key={l} onClick={() => setLang(l as keyof typeof copy)} className={lang === l ? 'text-lime' : 'text-white/60'}>{l}</button>)}</div><button onClick={() => setMenu(!menu)} className="md:hidden" aria-label="Open navigation"><span className="block h-px w-6 bg-white mb-1.5"/><span className="block h-px w-6 bg-white"/></button></div>
      </div>
      {menu && <div className="bg-ink px-6 py-6 md:hidden"><div className="grid gap-4 text-sm font-bold">{t.nav.map((x, i) => <a onClick={() => setMenu(false)} key={x} href={['/products','/oem','/about','#contact'][i]}>{x}</a>)}</div><div className="mt-5 flex gap-4 text-xs">{Object.keys(copy).map(l => <button key={l} onClick={() => setLang(l as keyof typeof copy)}>{l}</button>)}</div></div>}
    </header>

    <section id="top" className="relative min-h-[760px] overflow-hidden bg-ink text-white lg:min-h-[800px]">
      <Image fill priority className="object-cover opacity-50" src="https://images.unsplash.com/photo-1481437156560-3205f6a55735?auto=format&fit=crop&w=2000&q=90" alt="Glowing decorative light installation" />
      <div className="absolute inset-0 bg-gradient-to-r from-ink via-ink/70 to-transparent"/>
      <div className="absolute inset-0 grid-lines opacity-20"/>
      <div className="relative mx-auto flex min-h-[760px] max-w-[1440px] flex-col justify-end px-6 pb-12 pt-36 lg:min-h-[800px] lg:px-10 lg:pb-16">
        <p className="mb-8 text-[10px] font-bold tracking-[.2em] text-lime">{t.eyebrow}</p>
        <h1 className="max-w-4xl whitespace-pre-line text-5xl font-bold leading-[.91] tracking-[-.065em] sm:text-7xl lg:text-8xl">{t.hero}</h1>
        <div className="mt-10 flex flex-col justify-between gap-8 border-t border-white/30 pt-5 sm:flex-row sm:items-end"><p className="max-w-md text-sm leading-6 text-white/75">{t.intro}</p><a href="#products" className="group flex items-center gap-4 text-xs font-bold uppercase tracking-[.15em]">{t.cta}<span className="grid h-10 w-10 place-items-center rounded-full bg-lime text-lg text-ink transition group-hover:translate-x-1">↘</span></a></div>
      </div>
    </section>

    <section className="bg-lime px-6 py-7 lg:px-10"><div className="mx-auto flex max-w-[1440px] items-center justify-between"><span className="text-xs font-bold uppercase tracking-[.14em]">North America · South America · Europe · Africa · Middle East · Australia</span><span className="hidden text-2xl sm:block">✦</span></div></section>

    <section id="products" className="mx-auto max-w-[1440px] px-6 py-20 lg:px-10 lg:py-28"><div className="mb-12 flex items-end justify-between"><div><p className="text-xs font-bold tracking-[.16em] text-steel">/ 01 — {t.product}</p><h2 className="mt-3 max-w-xl text-4xl font-bold tracking-[-.055em] lg:text-5xl">{t.systems}</h2></div><a href="#contact" className="hidden text-xs font-bold uppercase tracking-[.12em] underline underline-offset-8 sm:block">{t.view} ↗</a></div><div className="grid gap-px overflow-hidden bg-ink border border-ink sm:grid-cols-2 lg:grid-cols-4">{products.map((p) => <article key={p.n} className="group relative min-h-[420px] overflow-hidden bg-white p-5"><Image fill className="object-cover transition duration-500 group-hover:scale-105" src={p.image} alt={p.title.replace('\n',' ')} /><div className="absolute inset-0 bg-gradient-to-t from-ink via-ink/10 to-transparent"/><div className="relative flex h-full flex-col justify-between text-white"><span className="text-xs font-bold">{p.n}</span><div><p className="mb-2 text-[10px] font-bold tracking-[.14em] text-lime">{p.type}</p><h3 className="whitespace-pre-line text-3xl font-bold leading-none tracking-[-.055em]">{p.title}</h3></div></div></article>)}</div></section>

    <section id="about" className="bg-ink text-white"><div className="mx-auto grid max-w-[1440px] lg:grid-cols-[.8fr_1.2fr]"><div className="grid-lines flex min-h-[340px] items-end p-6 lg:p-10"><div><p className="text-xs font-bold tracking-[.16em] text-lime">/ 02 — QUNXINGHUI</p><p className="mt-5 max-w-xs text-2xl font-bold tracking-[-.04em]">{t.proof}</p></div></div><div className="p-6 sm:p-10 lg:p-16"><p className="max-w-2xl text-3xl font-bold leading-[1.05] tracking-[-.055em] lg:text-5xl">{t.proofText}</p><div className="mt-16 grid grid-cols-2 gap-6 border-t border-white/20 pt-6 sm:grid-cols-3"><div><strong className="block text-4xl tracking-[-.06em]">12+</strong><span className="mt-2 block text-xs text-white/55">{t.stat}</span></div><div><strong className="block text-4xl tracking-[-.06em]">40+</strong><span className="mt-2 block text-xs text-white/55">countries supplied</span></div><div><strong className="block text-4xl tracking-[-.06em]">24h</strong><span className="mt-2 block text-xs text-white/55">quote response</span></div></div></div></div></section>

    <section id="capabilities" className="mx-auto max-w-[1440px] px-6 py-20 lg:px-10 lg:py-28"><div className="grid gap-10 lg:grid-cols-2 lg:gap-20"><div><p className="text-xs font-bold tracking-[.16em] text-steel">/ 03 — CAPABILITIES</p><h2 className="mt-3 text-5xl font-bold leading-[.95] tracking-[-.06em] lg:text-7xl">{t.oem}</h2></div><div className="lg:pt-12"><p className="max-w-md text-lg leading-7 text-steel">{t.oemText}</p><div className="mt-10 grid grid-cols-2 gap-px bg-ink border border-ink"><div className="bg-mist p-5"><b className="text-xs">01 / PRODUCT DEVELOPMENT</b><p className="mt-8 text-sm text-steel">Concept, samples and packaging systems aligned to your market.</p></div><div className="bg-mist p-5"><b className="text-xs">02 / QUALITY CONTROL</b><p className="mt-8 text-sm text-steel">AQL inspection and reliable production follow-through.</p></div></div><a href="#contact" className="mt-8 inline-flex items-center gap-3 rounded-full bg-ink px-5 py-3 text-xs font-bold uppercase tracking-[.12em] text-white">{t.consult} <span className="text-lime">↗</span></a></div></div></section>

    <section id="contact" className="bg-lime"><div className="mx-auto grid max-w-[1440px] lg:grid-cols-2"><div className="p-6 py-16 lg:p-10 lg:py-24"><p className="text-xs font-bold tracking-[.16em]">/ 04 — CONTACT</p><h2 className="mt-4 max-w-lg text-5xl font-bold leading-[.95] tracking-[-.06em] lg:text-7xl">{t.formTitle}</h2><p className="mt-10 text-sm leading-6">Qunxinghui (Shenzhen) Technology Co., LTD.<br/>Shenzhen, Guangdong, China<br/><br/>sales@qunxinghui-lighting.com</p></div><form onSubmit={submit} className="bg-ink p-6 py-16 text-white lg:p-10 lg:py-24">{sent ? <div className="grid min-h-72 place-items-center text-center text-3xl font-bold tracking-[-.04em]">{t.success}</div> : <><label className="block border-b border-white/30 py-4 text-xs font-bold tracking-[.12em]">YOUR NAME<input required aria-label="Your name" className="mt-3 block w-full bg-transparent text-base font-normal outline-none placeholder:text-white/40" placeholder="Name" /></label><label className="block border-b border-white/30 py-4 text-xs font-bold tracking-[.12em]">WORK EMAIL<input required type="email" aria-label="Work email" className="mt-3 block w-full bg-transparent text-base font-normal outline-none placeholder:text-white/40" placeholder="you@company.com" /></label><label className="block border-b border-white/30 py-4 text-xs font-bold tracking-[.12em]">WHAT ARE YOU SOURCING?<textarea required aria-label="Project details" className="mt-3 block h-20 w-full resize-none bg-transparent text-base font-normal outline-none placeholder:text-white/40" placeholder="Tell us about your project" /></label><button className="mt-8 flex items-center gap-4 text-xs font-bold uppercase tracking-[.14em]">{t.send}<span className="grid h-10 w-10 place-items-center rounded-full bg-lime text-xl text-ink">↗</span></button></>}</form></div></section>
    <footer className="bg-ink px-6 py-8 text-white lg:px-10"><div className="mx-auto flex max-w-[1440px] flex-col gap-4 sm:flex-row sm:items-center sm:justify-between"><p className="text-lg font-bold tracking-[-.04em]">{t.footer}</p><p className="text-[10px] tracking-[.1em] text-white/50">© 2026 QUNXINGHUI (SHENZHEN) TECHNOLOGY CO., LTD.</p></div></footer>
  </main>;
}
import Link from 'next/link';
import Image from 'next/image';
export const metadata = { title: 'LED Product Catalog | Qunxinghui', description: 'Christmas, decorative, outdoor and indoor LED lighting catalog for wholesale partners.' };
const rows = [['Christmas lights','Seasonal strings, motifs, trees and party illumination','https://images.unsplash.com/photo-1512389142860-9c449e58a543?auto=format&fit=crop&w=1300&q=85'],['Decorative lighting','Atmospheric lighting for retail, hospitality and home','https://images.unsplash.com/photo-1513506003901-1e6a229e2d15?auto=format&fit=crop&w=1300&q=85'],['Outdoor lighting','Weather-ready garden, façade and landscape solutions','https://images.unsplash.com/photo-1520483601560-389dff434fdf?auto=format&fit=crop&w=1300&q=85'],['Indoor lighting','Functional and decorative LED essentials','https://images.unsplash.com/photo-1540932239986-30128078f3c5?auto=format&fit=crop&w=1300&q=85']];
export default function Products(){return <main className="min-h-screen bg-mist"><header className="flex items-center justify-between bg-ink px-6 py-5 text-white lg:px-10"><Link href="/" className="text-xl font-black tracking-[-.08em]">QXH<span className="text-lime">/</span></Link><Link href="/#contact" className="text-xs font-bold uppercase tracking-[.14em]">Request catalog ↗</Link></header><section className="mx-auto max-w-[1440px] px-6 py-16 lg:px-10 lg:py-24"><p className="text-xs font-bold tracking-[.16em] text-steel">/ PRODUCT CATALOG</p><h1 className="mt-4 max-w-4xl text-5xl font-bold tracking-[-.065em] lg:text-7xl">LED ranges ready for your market.</h1><p className="mt-6 max-w-xl text-lg leading-7 text-steel">A focused selection of dependable lighting systems, prepared for distributors, wholesalers and international retailers.</p><div className="mt-16 grid gap-6 sm:grid-cols-2">{rows.map(([title,detail,image],i)=><article key={title} className="group overflow-hidden bg-white shadow-card"><div className="relative h-72 overflow-hidden"><Image fill src={image} alt={title} className="object-cover transition duration-500 group-hover:scale-105"/></div><div className="p-6"><span className="text-xs font-bold text-steel">0{i+1}</span><h2 className="mt-8 text-3xl font-bold tracking-[-.05em]">{title}</h2><p className="mt-3 text-sm leading-6 text-steel">{detail}</p><Link href="/#contact" className="mt-7 inline-block text-xs font-bold uppercase tracking-[.13em] underline underline-offset-8">Enquire about this range ↗</Link></div></article>)}</div></section></main>}
/** @type {import('next').NextConfig} */
const nextConfig = {
  images: { remotePatterns: [{ protocol: 'https', hostname: 'images.unsplash.com' }] }
};
export default nextConfig;
{
  "name": "qunxinghui-lighting",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  },
  "dependencies": {
    "next": "14.2.15",
    "react": "18.3.1",
    "react-dom": "18.3.1"
  },
  "devDependencies": {
    "autoprefixer": "10.4.20",
    "postcss": "8.4.47",
    "tailwindcss": "3.4.13"
  }
}
export default { plugins: { tailwindcss: {}, autoprefixer: {} } };
import type { Config } from 'tailwindcss';
const config: Config = { content: ['./app/**/*.{js,ts,jsx,tsx}'], theme: { extend: { colors: { ink: '#101518', lime: '#d5ff36', mist: '#f2f3ee', steel: '#6b7477' }, fontFamily: { sans: ['Arial', 'Helvetica', 'sans-serif'] }, boxShadow: { card: '0 20px 50px rgba(16,21,24,.10)' } } }, plugins: [] };
export default config；
