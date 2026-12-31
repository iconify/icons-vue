<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="au1eqacsw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:megaphone-fill-round" /></template>
<style>
.au1eqacsw {
  fill: currentColor;
  d: path("M12 15.618V6.382l4.553-2.276c1.12-.56 2.457-.597 3.583-.034c.534.267.996.658 1.328 1.154C21.816 5.753 22 6.367 22 7v8c0 .633-.184 1.247-.536 1.774a3.44 3.44 0 0 1-1.328 1.154c-1.126.563-2.463.526-3.583-.034ZM10 7v6H5a3 3 0 0 1 0-6Zm0 8v4a3 3 0 1 1-6 0v-4Z");
}

</style>
