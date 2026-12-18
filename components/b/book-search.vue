<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zj7nqybvr.css';
import '../../css/d/d9yv71b2e.css';
import '../../css/m/mieitetne.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zj7nqybvr"/><path class="d9yv71b2e"/><line x1="9" x2="15" y1="7.5" y2="7.5"/><path class="mieitetne"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:book-search" /></template>
