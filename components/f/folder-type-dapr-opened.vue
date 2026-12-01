<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<path class="qe8nmjbvj"/><path class="y_n3--vng"/><path class="m-pnfgb5h"/><path class="fnf9fqbdy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:folder-type-dapr-opened" /></template>
<style>
.fnf9fqbdy {
  fill: var(--svg-color--20329b, #20329b);
  d: path("M9.37 29.9h6.03v-1.6h2.4v-9.14h-4.55a.25.25 0 0 0-.25.26v8.29H9.37a.47.47 0 0 0-.47.47v1.25a.47.47 0 0 0 .47.47");
}

.m-pnfgb5h {
  fill: var(--svg-color--0d2192, #0d2192);
  d: path("M29.43 27.7h-3.46v-8.28a.25.25 0 0 0-.25-.26H13.25a.25.25 0 0 0-.25.26v8.29H9.37a.47.47 0 0 0-.47.47v1.25a.47.47 0 0 0 .47.47h20.06a.47.47 0 0 0 .47-.47v-1.25a.47.47 0 0 0-.47-.47");
}

.qe8nmjbvj {
  fill: var(--svg-color--7b8bdb, #7b8bdb);
  d: path("M27.5 5.5h-9.3l-2.1 4.2H4.4v16.8h25.2v-21Zm0 18.7H6.6V11.8h20.8Zm0-14.5h-8.2l1.1-2.1h7.1Z");
}

.y_n3--vng {
  fill: var(--svg-color--7b8bdb, #7b8bdb);
  d: path("M25.7 13.7H.5l3.8 12.8h25.2z");
}

</style>
