<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hgi6rxzak.css';
import '../../css/e/ex5s_ohpt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hgi6rxzak"/><line x1="17" x2="17" y1="7.75" y2="3.5"/><path class="ex5s_ohpt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:phone-merge" /></template>
