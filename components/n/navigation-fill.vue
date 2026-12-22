<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="did-u7fld"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:navigation-fill" /></template>
<style>
.did-u7fld {
  fill: currentColor;
  d: path("M19.419 7.419a1.828 1.828 0 0 1 .239 3.37l-5.614 2.807c-.195.098-.35.253-.448.447l-2.807 5.615a1.828 1.828 0 0 1-3.37-.239L2.684 5.214a1.999 1.999 0 0 1 2.53-2.53Z");
}

</style>
