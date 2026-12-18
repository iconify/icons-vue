<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/y39lupb1i.css';
import '../../css/b/bme3sy75x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="y39lupb1i"/><path class="bme3sy75x"/><line x1="8" x2="12" y1="13.5" y2="13.5"/><line x1="14.5" x2="16" y1="13.5" y2="13.5"/><line x1="8" x2="12" y1="17" y2="17"/><line x1="14.5" x2="16" y1="17" y2="17"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bank-statement" /></template>
