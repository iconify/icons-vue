<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jt9c6ob3r.css';
import '../../css/l/lizsncr_n.css';
import '../../css/n/n1yv5nlxt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jt9c6ob3r"/><circle class="lizsncr_n"/><line x1="15" x2="15" y1="15" y2="21"/><path class="n1yv5nlxt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:flamingo" /></template>
