<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="knva1go8a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-edit-fill-round" /></template>
<style>
.knva1go8a {
  fill: currentColor;
  d: path("M8 3h8c1.693 0 3.152 1.069 3.894 2.553L20.618 7H3.382l.724-1.447C4.848 4.069 6.307 3 8 3m13 6v7a5 5 0 0 1-1.464 3.536A5 5 0 0 1 16 21H8a5 5 0 0 1-5-5V9Zm-9.293 9.707L15 15.414a2 2 0 0 0 0-2.828L14.414 12a2 2 0 0 0-2.828 0l-3.293 3.293A1 1 0 0 0 8 16v2a1 1 0 0 0 1 1h2c.265 0 .52-.105.707-.293");
}

</style>
