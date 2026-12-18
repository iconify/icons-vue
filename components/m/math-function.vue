<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/ur4vhqb1l.css';
import '../../css/p/pnjn-obxt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ur4vhqb1l"/><line x1="4.25" x2="9.25" y1="9.5" y2="9.5"/><path class="pnjn-obxt"/><line x1="15.15" x2="17.65" y1="11.25" y2="14.75"/><line x1="17.65" x2="15.15" y1="11.25" y2="14.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:math-function" /></template>
