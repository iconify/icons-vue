<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<path class="da2q0sb-h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:file-type-light-mongo" /></template>
<style>
.da2q0sb-h {
  fill: var(--svg-color--001e2b, #001e2b);
  d: path("M18.21 5.21c-1.15-1.37-2.14-2.78-2.35-3.07q-.03-.03-.08 0c-.2.3-1.2 1.7-2.35 3.07c-9.92 12.72 1.56 21.31 1.56 21.31l.1.07c.09 1.32.3 3.23.3 3.23h.86s.21-1.9.3-3.23l.1-.08s11.48-8.57 1.56-21.3m-2.4 21.11s-.51-.44-.65-.67v-.02l.62-13.85s.06-.04.06 0l.62 13.85v.02c-.13.23-.65.67-.65.67");
}

</style>
