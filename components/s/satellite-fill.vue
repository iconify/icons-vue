<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jtg9blblw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:satellite-fill" /></template>
<style>
.jtg9blblw {
  fill: currentColor;
  d: path("M8 9.414L6.914 10.5a2 2 0 0 1-2.828 0L3 9.414a2 2 0 0 1 0-2.828L6.586 3a2 2 0 0 1 2.828 0L10.5 4.086a2 2 0 0 1 0 2.828L9.414 8l.836.836l.336-.336a2 2 0 0 1 2.828 0l2.086 2.086a2 2 0 0 1 0 2.828l-.336.336l.836.836l1.086-1.086a2 2 0 0 1 2.828 0L21 14.586a2 2 0 0 1 0 2.828L17.414 21a2 2 0 0 1-2.828 0L13.5 19.914a2 2 0 0 1 0-2.828L14.586 16l-.836-.836l-.336.336a2 2 0 0 1-2.828 0l-.336-.336l-1.043 1.043a.999.999 0 1 1-1.414-1.414l1.043-1.043l-.336-.336a2 2 0 0 1 0-2.828l.336-.336ZM10 22a7.98 7.98 0 0 1-5.657-2.343a8 8 0 0 1-1.714-2.543A7.9 7.9 0 0 1 2 14a1 1 0 0 1 2 0a5.98 5.98 0 0 0 1.757 4.243A5.98 5.98 0 0 0 10 20a1 1 0 0 1 0 2");
}

</style>
