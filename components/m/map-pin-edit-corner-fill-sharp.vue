<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dcblh4xbt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:map-pin-edit-corner-fill-sharp" /></template>
<style>
.dcblh4xbt {
  fill: currentColor;
  d: path("M11 18v3a1 1 0 0 1-1.555.832c-2.839-1.893-5.483-4.71-6.708-7.93c-.718-1.89-.993-4.028-.457-6.001A8 8 0 0 1 18 10.138a1 1 0 0 1-.75.951a2.94 2.94 0 0 0-1.373.785l-.002.001l-4 4A3 3 0 0 0 11 18M7 9a3 3 0 1 0 6 0a3 3 0 0 0-6 0m6 12v-3c0-.265.105-.52.293-.707l4-4a1 1 0 0 1 1.414 0l3 3a1 1 0 0 1 0 1.414l-4 4A1 1 0 0 1 17 22h-3a1 1 0 0 1-1-1");
}

</style>
