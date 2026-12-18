<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zmwzms-dy.css';
import '../../css/u/uq9y76b_h.css';
import '../../css/r/rphpf0b1r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zmwzms-dy"/><line x1="2.75" x2="21.25" y1="21" y2="21"/><path class="uq9y76b_h"/><line x1="6.5" x2="17.5" y1="18" y2="18"/><path class="rphpf0b1r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fire-station" /></template>
