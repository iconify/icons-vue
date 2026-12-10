<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":12,"height":12};
const content = `<path class="mir3mfb7k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:xbox-controller-12-filled" /></template>
<style>
.mir3mfb7k {
  fill: currentColor;
  d: path("M7.023 1.701a1.5 1.5 0 0 1 1.038-.179l.577.11a2 2 0 0 1 1.402 1.052c.766 1.508 1.353 2.762 1.593 3.84c.246 1.112.135 2.088-.533 2.979c-.56.747-1.571.579-2.077.004c-.313-.357-.661-.76-1-1.156a1 1 0 0 0-.762-.35H4.739c-.292 0-.57.128-.762.35c-.339.396-.687.799-1 1.156c-.506.575-1.518.743-2.078-.004C.232 8.612.12 7.636.367 6.524c.24-1.078.826-2.332 1.593-3.84c.28-.55.8-.936 1.402-1.051l.576-.11a1.5 1.5 0 0 1 1.038.178l.28.163c.153.09.327.137.505.137h.478c.177 0 .352-.048.505-.137zM6.001 3.75a.75.75 0 1 0 .001 1.501a.75.75 0 0 0-.001-1.501");
}

</style>
