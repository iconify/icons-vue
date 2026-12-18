<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r74nz77gr.css';
import '../../css/b/b5oa17s2e.css';
import '../../css/h/hxne87brl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="r74nz77gr"/><path class="b5oa17s2e"/><line x1="4" x2="20" y1="9" y2="9"/><path class="hxne87brl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fuse-box" /></template>
