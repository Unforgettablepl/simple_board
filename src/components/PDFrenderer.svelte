<script lang="ts">
  import { getDocument, GlobalWorkerOptions, type PDFDocumentProxy } from "pdfjs-dist/legacy/build/pdf.mjs";
  import workerUrl from "pdfjs-dist/legacy/build/pdf.worker.mjs?url";
  import VerySunnyShape from "../assets/VerySunnyShape.svg?raw"

  GlobalWorkerOptions.workerSrc = workerUrl;

  let { url }: {url: string} = $props();

  let document: PDFDocumentProxy|null = null;
  let isLoading: boolean = $state(true);
  let pageNum: number = 1;
  let queuePageNum: number|null = null;
  let canvas: HTMLCanvasElement;
  let ctx: CanvasRenderingContext2D | undefined;
  let containerWidth: number;
  let containerHeight: number;

  let isPageLoading: boolean = false;
  function renderPage(num: number) {
      if(document==null) {return;}
      isLoading = isPageLoading = true;
      document.getPage(num).then(function (page) {
        // 1. Get container width

      // 2. Calculate the required scale to fit the container
      const baseViewport = page.getViewport({ scale: 1 });
      const scale = Math.min(containerWidth / baseViewport.width,
                    containerHeight / baseViewport.height);
      const viewport = page.getViewport({ scale: scale });

      // 3. Handle high-DPI displays for crisp text
      const outputScale = window.devicePixelRatio || 1;

      // 4. Set physical canvas dimensions (high resolution)
      canvas.width = Math.floor(viewport.width * outputScale);
      canvas.height = Math.floor(viewport.height * outputScale);

      // 5. Set CSS dimensions (visual size)
      canvas.style.width = Math.floor(viewport.width) + "px";
      canvas.style.height = Math.floor(viewport.height) + "px";

      // 6. Pass a transform matrix to scale the rendering context
      const transform = outputScale !== 1
        ? [outputScale, 0, 0, outputScale, 0, 0]
        : undefined;

      const renderContext = {
        canvas: canvas,
        canvasContext: ctx,
        transform: transform,
        viewport: viewport
      };

      let renderTask = page.render(renderContext);

      renderTask.promise.then(function() {
        isLoading = isPageLoading = false;
        if (queuePageNum !== null) {
          renderPage(queuePageNum);
          queuePageNum = null;
        }
      });
    });
  }

  function queuePage(num: number) {
    if(document==null) {return;}
    if(isPageLoading) {
      queuePageNum = num;
    } else {
      renderPage(num);
    }
  }
  $effect(() => {
    ctx = canvas.getContext('2d')===null ? undefined : canvas.getContext('2d')!;
    getDocument(url).promise.then(
      function (doc: PDFDocumentProxy) {
        console.log("PDF loaded");
        document = doc;
        queuePage(pageNum);
      }
    );

  });

  export function nextPage() {
    if(document==null) {return;}
    if (pageNum < document.numPages) {
      pageNum++;
    }
    queuePage(pageNum);
  }
  export function prevPage() {
    if(document==null) {return;}
    if (pageNum > 1) {
      pageNum--;
    }
    queuePage(pageNum);
  }
</script>


<div bind:clientWidth={containerWidth} bind:clientHeight={containerHeight}
     class="pdfContainer fixed inset-0 flex justify-center items-center
     bg-gray-100">
  <canvas bind:this={canvas} id="pdfCanvas"></canvas>
</div>

{#if isLoading}
  <div class="loadScreenBlock fixed inset-0 z-50 bg-white/80 flex justify-center items-center">
    <span class="rounded-full bg-purple-900 h-1/10 aspect-square
     text-purple-200 [&>svg]:fill-current [&>svg_*]:fill-current
       p-2 [&>svg]:w-full [&>svg]:h-full animate-spin [animation-duration:1.7s]">
      {@html VerySunnyShape}
    </span>
  </div>
{/if}