<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h6b5tghsg.css';
import '../../css/l/l7bia5acn.css';
import '../../css/p/pxyheqb6v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h6b5tghsg"/><path class="l7bia5acn"/><path class="pxyheqb6v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:dollar-square" /></template>
