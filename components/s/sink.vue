<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/x_85i2r7a.css';
import '../../css/u/us3rbk39v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="x_85i2r7a"/><line x1="3" x2="21" y1="10.5" y2="10.5"/><path class="us3rbk39v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sink" /></template>
