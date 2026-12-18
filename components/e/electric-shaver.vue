<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/s5-9cx0gp.css';
import '../../css/c/c_yjxtx0o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="s5-9cx0gp"/><path class="c_yjxtx0o"/><line x1="12" x2="12" y1="12" y2="15"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:electric-shaver" /></template>
