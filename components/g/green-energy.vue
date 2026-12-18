<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/ydwe7jzvo.css';
import '../../css/b/bmgttd0nj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ydwe7jzvo"/><path class="bmgttd0nj"/><line x1="6" x2="3.25" y1="18" y2="20.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:green-energy" /></template>
