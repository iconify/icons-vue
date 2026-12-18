<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l9dq7nbef.css';
import '../../css/j/jjppvfuey.css';
import '../../css/o/ovhnv2a6l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="l9dq7nbef"/><path class="jjppvfuey"/><path class="ovhnv2a6l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sander" /></template>
