<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c1zpxy1rf.css';
import '../../css/o/opsmoubkw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="3.5" y1="3" y2="21"/><rect class="c1zpxy1rf"/><rect class="opsmoubkw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:object-align-left" /></template>
