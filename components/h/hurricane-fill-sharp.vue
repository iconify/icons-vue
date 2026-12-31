<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q62v5hbhl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hurricane-fill-sharp" /></template>
<style>
.q62v5hbhl {
  fill: currentColor;
  d: path("M10.059 7.391A5.003 5.003 0 0 1 17 12v.004c-.001 2.472-.686 5.002-2.207 6.981c-.689.894-1.542 1.658-2.539 2.193A6.8 6.8 0 0 1 9 22a8.1 8.1 0 0 1-3.148-.627a8.6 8.6 0 0 1-2.53-1.638a1 1 0 0 1 1.356-1.47a6.6 6.6 0 0 0 1.945 1.262A6.1 6.1 0 0 0 9 20c2.228-.001 3.959-1.495 4.941-3.391a5.03 5.03 0 0 1-3.888-.002A4.995 4.995 0 0 1 7 12c0-2.474.685-5.005 2.207-6.985c.689-.894 1.542-1.658 2.539-2.193A6.8 6.8 0 0 1 15 2a8.1 8.1 0 0 1 3.148.627c.933.393 1.79.948 2.53 1.638a1 1 0 0 1-1.356 1.47C18.127 4.633 16.633 4 15 4c-2.228.001-3.959 1.495-4.941 3.391M12 11a1 1 0 0 0 0 2h.01a1 1 0 0 0 0-2Z");
}

</style>
