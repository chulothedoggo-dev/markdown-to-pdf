<template>
  <div class="bg-[#f9f7f5] min-h-screen">
    <div class="max-w-7xl mx-auto my-4 sm:my-8 p-4 sm:p-8 bg-white rounded-2xl sm:rounded-3xl border border-gray-100 shadow-[0_2px_16px_rgba(0,0,0,0.06)]">
      <!-- Header -->
      <h1 class="text-4xl font-bold text-center mb-3 tracking-tight">
        <span class="bg-gradient-to-r from-gray-900 to-gray-600 bg-clip-text text-transparent">
          Markdown to PDF
        </span>
      </h1>
      <p class="text-gray-500 text-center mb-8 text-sm font-medium tracking-wide">
        Built with Vue 3
      </p>

      <!-- Two-column layout -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <!-- Editor -->
        <div>
          <div class="flex items-center justify-between mb-2 px-1">
            <label class="text-sm font-semibold text-gray-700 flex items-center gap-1.5">
              <svg
                class="w-4 h-4"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              ><path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"
              /></svg>
              Editor
            </label>
            <span class="text-xs text-gray-400">{{ wordCount }} words</span>
          </div>
          <label
            for="markdown-editor"
            class="sr-only"
          >Markdown input</label>
          <textarea
            id="markdown-editor"
            v-model="markdown"
            aria-label="Markdown editor"
            placeholder="# Sample Markdown&#10;&#10;**Bold text** and *italic text*&#10;&#10;- List item 1&#10;- List item 2&#10;- List item 3&#10;&#10;```javascript&#10;const greeting = 'Hello, World!';&#10;console.log(greeting);&#10;```&#10;&#10;### A subheading&#10;&#10;Some regular text with a [link](https://example.com)."
            class="w-full min-h-[500px] p-4 font-mono text-sm border border-gray-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-brand-500 focus:ring-offset-2 resize-none bg-gray-50/50 placeholder:text-gray-400"
          />
        </div>

        <!-- Preview -->
        <div>
          <div class="flex items-center justify-between mb-2 px-1">
            <label class="text-sm font-semibold text-gray-700 flex items-center gap-1.5">
              <svg
                class="w-4 h-4"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              ><path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"
              /><path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"
              /></svg>
              Preview
            </label>
            <span class="text-xs text-gray-400">PDF Output</span>
          </div>
          <div
            ref="previewRef"
            class="preview prose prose-sm sm:prose lg:prose-lg h-[500px] p-4 border border-gray-100 rounded-xl bg-gray-50/30 overflow-y-auto relative"
            aria-live="polite"
            aria-label="Markdown preview"
          >
            <div
              v-if="!sanitizedHtml"
              class="absolute inset-0 flex flex-col items-center justify-center text-gray-400"
            >
              <svg
                class="w-12 h-12 mb-2 opacity-50"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              ><path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="1.5"
                d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"
              /></svg>
              <p class="text-sm">
                Start typing to see preview
              </p>
            </div>
            <div
              v-else
              v-html="sanitizedHtml"
            />
          </div>
        </div>
      </div>

      <!-- Footer with action buttons -->
      <div class="flex flex-wrap gap-4 mt-8 items-center">
        <button
          aria-label="Generate PDF document"
          :disabled="isLoading"
          class="px-6 py-2.5 bg-gray-900 text-white rounded-xl font-medium hover:bg-gray-800 active:bg-gray-700 active:scale-[0.98] disabled:opacity-50 disabled:cursor-not-allowed transition-all duration-200 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-brand-500 focus-visible:ring-offset-2"
          @click="generatePdf"
        >
          <svg
            v-if="isLoading"
            class="animate-spin -ml-1 mr-2 h-4 w-4 text-white inline"
            xmlns="http://www.w3.org/2000/svg"
            fill="none"
            viewBox="0 0 24 24"
          >
            <circle
              class="opacity-25"
              cx="12"
              cy="12"
              r="10"
              stroke="currentColor"
              stroke-width="4"
            />
            <path
              class="opacity-75"
              fill="currentColor"
              d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"
            />
          </svg>
          <span v-if="isLoading">Generating...</span>
          <span v-else>Generate PDF</span>
        </button>

        <button
          aria-label="Copy HTML to clipboard"
          :disabled="isLoading"
          class="px-6 py-2.5 bg-gray-100 text-gray-700 rounded-xl font-medium hover:bg-gray-200 active:bg-gray-300 active:scale-[0.98] disabled:opacity-50 disabled:cursor-not-allowed transition-all duration-200 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-brand-500 focus-visible:ring-offset-2"
          @click="copyHtml"
        >
          Copy HTML
        </button>

        <button
          aria-label="Clear all content"
          :disabled="isLoading"
          class="px-6 py-2.5 bg-gray-50 text-gray-500 rounded-xl font-medium hover:bg-gray-100 active:bg-gray-200 active:scale-[0.98] disabled:opacity-50 disabled:cursor-not-allowed transition-all duration-200 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-red-500 focus-visible:ring-offset-2"
          @click="clear"
        >
          Clear
        </button>
      </div>

      <!-- Footer with Ko-fi -->
      <div class="mt-6 pt-6 border-t border-gray-100 flex items-center justify-between">
        <span class="text-xs text-gray-400">
          Open source under MIT
        </span>
        <a
          href="https://ko-fi.com/chulothedoggo"
          target="_blank"
          rel="noopener noreferrer"
          class="opacity-70 hover:opacity-100 transition-opacity"
          aria-label="Support me on Ko-fi"
        >
          <img
            src="https://img.shields.io/badge/Support%20me%20on-Ko--fi-FF5E5B?style=flat&logo=ko-fi"
            alt="Support me on Ko-fi"
            height="22"
          >
        </a>
      </div>
    </div>

    <!-- Toast notification -->
    <Teleport to="body">
      <Transition
        enter-active-class="transition duration-300 ease-out"
        enter-from-class="translate-y-4 opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-200 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="translate-y-4 opacity-0"
      >
        <div
          v-if="toast.show"
          class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 px-5 py-3 rounded-xl shadow-lg text-sm font-medium transition-colors"
          :class="{
            'bg-gray-900 text-white': toast.type === 'success',
            'bg-red-600 text-white': toast.type === 'error',
            'bg-amber-500 text-white': toast.type === 'warning'
          }"
          role="status"
          aria-live="polite"
        >
          {{ toast.message }}
        </div>
      </Transition>
    </Teleport>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from 'vue'
import { marked } from 'marked'
import DOMPurify from 'dompurify'
import html2canvas from 'html2canvas'
import jsPDF from 'jspdf'

const markdown = ref('')
const previewRef = ref(null)
const isLoading = ref(false)
const toast = ref({ show: false, message: '', type: 'success' })
let toastTimeout = null

const STORAGE_KEY = 'md-to-pdf-content'

const wordCount = computed(() => {
  if (!markdown.value.trim()) return 0
  return markdown.value.trim().split(/\s+/).length
})

// Load saved content on mount
onMounted(() => {
  try {
    const saved = localStorage.getItem(STORAGE_KEY)
    if (saved) markdown.value = saved
  } catch (e) {
    console.warn('Failed to load saved content:', e)
  }
})

// Auto-save with debounce
let saveTimeout = null
watch(markdown, (val) => {
  if (saveTimeout) clearTimeout(saveTimeout)
  saveTimeout = setTimeout(() => {
    try {
      localStorage.setItem(STORAGE_KEY, val)
    } catch (e) {
      console.warn('Failed to save content:', e)
    }
  }, 500)
})

const showToast = (message, type = 'success', duration = 3000) => {
  if (toastTimeout) clearTimeout(toastTimeout)
  toast.value = { show: true, message, type }
  toastTimeout = setTimeout(() => { toast.value.show = false }, duration)
}

const sanitizedHtml = computed(() => {
  if (!markdown.value) return ''
  const rawHtml = marked(markdown.value)
  return DOMPurify.sanitize(rawHtml)
})

const generatePdf = async () => {
  if (!previewRef.value || !sanitizedHtml.value) {
    showToast('Please enter some Markdown first!', 'warning')
    return
  }

  isLoading.value = true

  try {
    // Create a hidden clone with full content (no scroll/height restrictions)
    const clone = previewRef.value.cloneNode(true)
    clone.style.position = 'absolute'
    clone.style.left = '-9999px'
    clone.style.top = '0'
    clone.style.width = `${previewRef.value.offsetWidth}px`
    clone.style.height = 'auto'
    clone.style.maxHeight = 'none'
    clone.style.overflow = 'visible'
    document.body.appendChild(clone)

    const canvas = await html2canvas(clone, {
      scale: 2,
      useCORS: true,
      logging: false,
      windowWidth: clone.scrollWidth,
      windowHeight: clone.scrollHeight
    })

    document.body.removeChild(clone)

    const pdf = new jsPDF('p', 'mm', 'a4')

    const pdfPageWidth = pdf.internal.pageSize.getWidth()
    const pdfPageHeight = pdf.internal.pageSize.getHeight()
    const margin = 10
    const contentWidth = pdfPageWidth - 2 * margin
    const contentHeight = pdfPageHeight - 2 * margin

    const imgWidth = canvas.width
    const imgHeight = canvas.height

    const ratio = contentWidth / imgWidth
    const scaledHeight = imgHeight * ratio

    let yOffset = 0
    let firstPage = true

    // Split the image into page-sized chunks
    while (yOffset < scaledHeight) {
      if (!firstPage) {
        pdf.addPage()
      }

      const pageContentHeight = Math.min(contentHeight, scaledHeight - yOffset)

      // Create a canvas for this page slice
      const sliceCanvas = document.createElement('canvas')
      sliceCanvas.width = imgWidth
      const sliceHeight = pageContentHeight / ratio
      sliceCanvas.height = Math.ceil(sliceHeight)

      const ctx = sliceCanvas.getContext('2d')
      const sourceY = Math.floor((yOffset / ratio))
      const sourceSliceHeight = Math.floor(sliceHeight)

      ctx.drawImage(
        canvas,
        0, sourceY,
        imgWidth, sourceSliceHeight,
        0, 0,
        imgWidth, sourceSliceHeight
      )

      pdf.addImage(sliceCanvas.toDataURL('image/png'), 'PNG', margin, margin, contentWidth, pageContentHeight)

      yOffset += contentHeight
      firstPage = false
    }

    pdf.save('document.pdf')
  } catch (error) {
    console.error('PDF generation failed:', error)
    showToast('PDF generation failed. Please try again.', 'error', 5000)
  } finally {
    isLoading.value = false
  }
}

const copyHtml = async () => {
  if (!sanitizedHtml.value) {
    showToast('Please enter some Markdown first!', 'warning')
    return
  }

  try {
    await navigator.clipboard.writeText(sanitizedHtml.value)
    showToast('HTML copied to clipboard!', 'success')
  } catch (error) {
    console.error('Copy failed:', error)
    showToast('Failed to copy HTML.', 'error')
  }
}

const clear = () => {
  markdown.value = ''
}
</script>

<style scoped>
.preview :deep(h1) { @apply text-3xl font-bold mb-4; }
.preview :deep(h2) { @apply text-2xl font-bold mb-3; }
.preview :deep(h3) { @apply text-xl font-bold mb-2; }
.preview :deep(p) { @apply mb-4; }
.preview :deep(ul) { @apply list-disc pl-6 mb-4; }
.preview :deep(ol) { @apply list-decimal pl-6 mb-4; }
.preview :deep(:not(pre) > code) { @apply bg-gray-100 text-gray-900 px-1.5 py-0.5 rounded text-sm font-mono; }
.preview :deep(pre) { @apply bg-gray-900 text-gray-100 p-4 rounded-lg overflow-x-auto mb-4; }
.preview :deep(pre code) { @apply bg-transparent p-0 text-inherit; }
.preview :deep(blockquote) { @apply border-l-4 border-gray-300 pl-4 italic mb-4; }
.preview :deep(a) { @apply text-brand-600 hover:text-brand-700 hover:underline; }
.preview :deep(img) { @apply max-w-full h-auto; }
.preview :deep(hr) { @apply border-gray-300 my-6; }
.preview :deep(table) { @apply w-full border-collapse mb-4; }
.preview :deep(th), .preview :deep(td) { @apply border border-gray-300 px-3 py-2; }
.preview :deep(th) { @apply bg-gray-50 font-semibold; }
</style>
