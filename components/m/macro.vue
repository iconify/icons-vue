<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fz9on2bwt.css';
import '../../css/b/b4gmjacvf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fz9on2bwt"/><line x1="12" x2="12" y1="14" y2="21"/><path class="b4gmjacvf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:macro" /></template>
