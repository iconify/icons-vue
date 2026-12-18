<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c7q9cg9gy.css';
import '../../css/y/yxb5u0b-u.css';
import '../../css/s/ss4a2bcsd.css';
import '../../css/x/x3engonlz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="c7q9cg9gy"/><line x1="7.5" x2="7.5" y1="9.25" y2="15"/><path class="yxb5u0b-u"/><line x1="7.5" x2="14" y1="10.75" y2="12.5"/><path class="ss4a2bcsd"/><rect class="x3engonlz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:traveler" /></template>
