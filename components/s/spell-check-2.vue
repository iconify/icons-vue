<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zokbcebgd.css';
import '../../css/l/l0v-b4kbr.css';
import '../../css/z/z-exbpbri.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zokbcebgd"/><path class="l0v-b4kbr"/><path class="z-exbpbri"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:spell-check-2" /></template>
