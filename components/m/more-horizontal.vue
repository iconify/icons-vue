<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/udjc14p8n.css';
import '../../css/k/k5cuun4bu.css';
import '../../css/z/zcwz-nomc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="udjc14p8n"/><circle class="k5cuun4bu"/><circle class="zcwz-nomc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:more-horizontal" /></template>
