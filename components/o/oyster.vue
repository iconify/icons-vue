<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgs63sbkq.css';
import '../../css/y/ytopibb5c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jgs63sbkq"/><circle class="ytopibb5c"/><line x1="8.75" x2="10.25" y1="5" y2="9.25"/><line x1="15.25" x2="13.75" y1="5" y2="9.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:oyster" /></template>
