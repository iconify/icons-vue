<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u37qdgq4u.css';
import '../../css/g/g5ifjzg0h.css';
import '../../css/y/yk0h6ib3o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="u37qdgq4u"/><line x1="6" x2="6" y1="9" y2="15"/><path class="g5ifjzg0h"/><rect class="yk0h6ib3o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:iso" /></template>
