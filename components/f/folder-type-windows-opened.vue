<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<path class="q9efswbws"/><path class="q1imd7ygz"/><path class="z2i_8-tij"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:folder-type-windows-opened" /></template>
<style>
.q1imd7ygz {
  fill: var(--svg-color--7baddb, #7baddb);
  d: path("M25.7 13.7H.5l3.8 12.8h25.2z");
}

.q9efswbws {
  fill: var(--svg-color--7baddb, #7baddb);
  d: path("M27.5 5.5h-9.3l-2.1 4.2H4.4v16.8h25.2v-21Zm0 18.7H6.6V11.8h20.8Zm0-14.5h-8.2l1.1-2.1h7.1Z");
}

.z2i_8-tij {
  fill: var(--svg-color--0078d6, #0078d6);
  d: path("m8.9 11.87l8.58-1.16v8.25l-8.58.05Zm8.58 8.04v8.26L8.91 27v-7.14Zm1.04-9.35L29.9 8.9v9.96l-11.38.09Zm11.38 9.43v9.91l-11.38-1.6l-.02-8.33Z");
}

</style>
