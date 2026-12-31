<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nsuqc7qyu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-search-fill-round" /></template>
<style>
.nsuqc7qyu {
  fill: currentColor;
  d: path("M8 3h8c1.693 0 3.152 1.069 3.894 2.553L20.618 7H3.382l.724-1.447C4.848 4.069 6.307 3 8 3m13 6v7a5 5 0 0 1-1.464 3.536A5 5 0 0 1 16 21H8a5 5 0 0 1-5-5V9Zm-5.293 8.293l-1.128-1.128a3.5 3.5 0 1 0-1.414 1.414l1.128 1.128a.999.999 0 1 0 1.414-1.414");
}

</style>
