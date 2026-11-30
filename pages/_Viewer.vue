<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from "vue";
import type { PDFDocumentLoadingTask, RenderTask } from "pdfjs-dist";
import workerSrc from "pdfjs-dist/legacy/build/pdf.worker.min.mjs?url";

const props = defineProps<{ slug: string; title: string; pages: number; aspect: number }>();

const root = ref<HTMLElement>();
const stage = ref<HTMLElement>();
const current = ref(1);
const rendered = ref(false);

type Frame = { key: string; canvas: HTMLCanvasElement };

let loading: PDFDocumentLoadingTask | undefined;
let rendering: RenderTask | undefined;
let pending: string | undefined;
let token = 0;
let shown: Frame | undefined;
let previous: Frame | undefined;

function present(el: HTMLElement, frame: Frame) {
	shown?.canvas.remove();
	el.prepend(frame.canvas);
	// Keep one previous frame, up to 16 MiB of canvas pixels.
	previous = shown && shown.canvas.width * shown.canvas.height <= 4 * 1024 * 1024 ? shown : undefined;
	shown = frame;
	rendered.value = true;
}

async function show(n: number) {
	const pageNumber = Math.min(Math.max(n, 1), props.pages);
	current.value = pageNumber;
	const el = stage.value;
	if (!loading || !el) return;
	const width = el.clientWidth;
	const height = el.clientHeight;
	const pixelRatio = devicePixelRatio;
	if (!width || !height) return;
	const key = `${pageNumber}:${width}:${height}:${pixelRatio}`;
	if (key === pending) return;

	const my = ++token;
	rendering?.cancel();
	rendering = undefined;
	pending = undefined;
	if (key === shown?.key) return;
	if (previous?.key === key) {
		present(el, previous);
		return;
	}

	pending = key;
	try {
		const pdf = await loading.promise;
		if (my !== token) return;
		const page = await pdf.getPage(pageNumber);
		if (my !== token) return;
		const base = page.getViewport({ scale: 1 });
		const fitW = Math.min(width, height * (base.width / base.height));
		const viewport = page.getViewport({ scale: (fitW * pixelRatio) / base.width });
		const canvas = document.createElement("canvas");
		canvas.width = Math.floor(viewport.width);
		canvas.height = Math.floor(viewport.height);
		canvas.style.width = `${Math.floor(fitW)}px`;
		rendering = page.render({ canvas, viewport });
		await rendering.promise;
		if (my === token) present(el, { key, canvas });
	} catch (error) {
		if (my === token) console.error("PDF rendering failed", error);
	} finally {
		if (my === token) {
			pending = undefined;
			rendering = undefined;
		}
	}
}

function onStageClick(e: MouseEvent) {
	const rect = stage.value!.getBoundingClientRect();
	show(current.value + (e.clientX - rect.left < rect.width / 3 ? -1 : 1));
}

function onKey(e: KeyboardEvent) {
	if (e.key === "ArrowRight") show(current.value + 1);
	else if (e.key === "ArrowLeft") show(current.value - 1);
}

function toggleFullscreen() {
	if (document.fullscreenElement) document.exitFullscreen();
	else root.value?.requestFullscreen?.();
}

let observer: ResizeObserver | undefined;
let resizeTimer: ReturnType<typeof setTimeout> | undefined;

onMounted(async () => {
	document.addEventListener("keydown", onKey);
	const { GlobalWorkerOptions, getDocument } = await import("pdfjs-dist/legacy/build/pdf.mjs");
	const el = stage.value;
	if (!el) return;
	GlobalWorkerOptions.workerSrc = workerSrc;
	loading = getDocument({
		url: `/pdf/${props.slug}.pdf`,
		cMapUrl: "/pdfjs/cmaps/",
		cMapPacked: true,
		standardFontDataUrl: "/pdfjs/standard_fonts/",
	});
	void show(current.value);
	observer = new ResizeObserver(() => {
		clearTimeout(resizeTimer);
		resizeTimer = setTimeout(() => show(current.value), 120);
	});
	observer.observe(el);
});

onBeforeUnmount(() => {
	++token;
	rendering?.cancel();
	void loading?.destroy();
	document.removeEventListener("keydown", onKey);
	observer?.disconnect();
	clearTimeout(resizeTimer);
});
</script>

<template>
	<div ref="root" class="viewer" :style="{ '--aspect': aspect }">
		<div ref="stage" class="stage" @click="onStageClick">
			<picture :hidden="rendered">
				<source :srcset="`/thumbs/${slug}.webp`" type="image/webp" />
				<img class="placeholder" :src="`/thumbs/${slug}.png`" :alt="title" fetchpriority="high" />
			</picture>
		</div>
		<div class="controls">
			<button type="button" aria-label="前へ" @click="show(current - 1)">
				<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M15 18l-6-6 6-6" /></svg>
			</button>
			<span class="counter">{{ current }} / {{ pages }}</span>
			<button type="button" aria-label="次へ" @click="show(current + 1)">
				<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M9 18l6-6-6-6" /></svg>
			</button>
			<button type="button" aria-label="全画面" class="fs" @click="toggleFullscreen">
				<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 9V4h5M20 9V4h-5M4 15v5h5M20 15v5h-5" /></svg>
			</button>
		</div>
	</div>
</template>
