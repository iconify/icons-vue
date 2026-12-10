<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":20,"height":20};
const content = `<path class="echc3-nwr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:text-drop-cap-20-regular" /></template>
<style>
.echc3-nwr {
  fill: currentColor;
  d: path("M16.5 15a.5.5 0 0 1 0 1h-13a.5.5 0 0 1 0-1zM7 3a.5.5 0 0 1 .466.318l3.5 9a.5.5 0 0 1-.932.364L8.991 10H5.01l-1.043 2.682a.5.5 0 0 1-.932-.364l3.5-9l.033-.068A.5.5 0 0 1 7 3m9.5 8.5a.5.5 0 0 1 0 1h-3a.5.5 0 0 1 0-1zM5.397 9h3.206L7 4.879zM16.5 8a.5.5 0 0 1 0 1h-3a.5.5 0 0 1 0-1zm0-3.5a.5.5 0 0 1 0 1h-3a.5.5 0 0 1 0-1z");
}

</style>
