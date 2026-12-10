<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":20,"height":20};
const content = `<path class="g50t-z8zp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:arrow-sync-horizontal-dismiss-20-regular" /></template>
<style>
.g50t-z8zp {
  fill: currentColor;
  d: path("M14.5 10a4.5 4.5 0 1 1 0 9a4.5 4.5 0 0 1 0-9m-8 2a.5.5 0 0 1 0 1H4.809a6 6 0 0 0 4.383 2.945q.15.547.403 1.042A7 7 0 0 1 4 13.607V15.5a.5.5 0 0 1-1 0v-3a.5.5 0 0 1 .5-.5zm9.854.646a.5.5 0 0 0-.707 0L14.5 13.794l-1.146-1.146a.5.5 0 1 0-.707.707l1.146 1.146l-1.146 1.146a.5.5 0 1 0 .707.707l1.146-1.146l1.146 1.146a.5.5 0 1 0 .707-.707L15.208 14.5l1.146-1.146a.5.5 0 0 0 0-.707M10 3a7 7 0 0 1 6 3.395V4.5a.5.5 0 0 1 1 0v3a.5.5 0 0 1-.5.5h-3a.5.5 0 0 1 0-1h1.691A5.99 5.99 0 0 0 10 4a6 6 0 0 0-5.98 5.5a.535.535 0 0 1-.52.5a.474.474 0 0 1-.482-.5A7 7 0 0 1 10 3");
}

</style>
