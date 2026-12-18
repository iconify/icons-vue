<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lxh7k0b2o.css';
import '../../css/j/jn6on7b5g.css';
import '../../css/p/pecr6-0bg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="lxh7k0b2o"/><line x1="10.25" x2="10.25" y1="8.25" y2="13.75"/><line x1="13.75" x2="13.75" y1="4.5" y2="13.75"/><circle class="jn6on7b5g"/><path class="pecr6-0bg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:whole-word" /></template>
