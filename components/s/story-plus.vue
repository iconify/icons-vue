<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jys-4_vyg.css';
import '../../css/y/yukx6eb0d.css';
import '../../css/p/pf9lljb4z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jys-4_vyg"/><circle class="yukx6eb0d"/><path class="pf9lljb4z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:story-plus" /></template>
