<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<path class="c4l8d1bff"/><path class="vo9dpfpmp"/><path class="ztpwb4brf"/><path class="fuv_7wbhl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:folder-type-template" /></template>
<style>
.c4l8d1bff {
  fill: var(--svg-color--bf8e55, #bf8e55);
  d: path("M27.5 5.5h-9.3l-2.1 4.2H4.4v16.8h25.2v-21Zm0 4.2h-8.2l1.1-2.1h7.1Z");
}

.fuv_7wbhl {
  fill: var(--svg-color--ff931e, #ff931e);
  d: path("M13.8 23.346h2.8v2.8h-2.8zm0-4.2h2.8v2.801h-2.8zm4.2 0h2.8v2.801H18zm4.2 0H25v2.801h-2.8zm-4.2 4.2h2.8v2.8H18zm4.2 0H25v2.8h-2.8z");
}

.vo9dpfpmp {
  fill: var(--svg-color--675f58, #675f58);
  d: path("M27.925 13.28H10.874A1.98 1.98 0 0 0 8.9 15.254v12.675a1.98 1.98 0 0 0 1.974 1.971h17.051a1.98 1.98 0 0 0 1.975-1.974V15.254a1.98 1.98 0 0 0-1.975-1.974");
}

.ztpwb4brf {
  fill: var(--svg-color--ccc, #ccc);
  d: path("M28.825 27.926a.905.905 0 0 1-.9.9H10.874a.905.905 0 0 1-.9-.9V16.52h18.85z");
}

</style>
