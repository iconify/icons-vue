<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xwgx8yb-u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:checkmark-text-bullet-24-filled" /></template>
<style>
.xwgx8yb-u {
  fill: currentColor;
  d: path("M3.498 18.502a1.5 1.5 0 1 1 0 2.999a1.5 1.5 0 0 1 0-3M21.002 19a1 1 0 0 1 .116 1.993l-.116.007H7.499a1 1 0 0 1-.117-1.993L7.499 19zM18.543 4.043a1 1 0 1 1 1.414 1.414l-10.25 10.25a1 1 0 0 1-1.414 0l-4.25-4.25a1 1 0 1 1 1.414-1.414L9 13.586z");
}

</style>
