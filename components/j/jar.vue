<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/no1ofwbdw.css';
import '../../css/g/g-9w6l-1x.css';
import '../../css/s/stho8bcxp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="no1ofwbdw"/><rect class="g-9w6l-1x"/><rect class="stho8bcxp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:jar" /></template>
