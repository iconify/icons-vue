<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/on2gcab4k.css';
import '../../css/h/hx5rp4bzs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="on2gcab4k"/><line x1="4.75" x2="19.25" y1="10" y2="10"/><path class="hx5rp4bzs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:soda" /></template>
