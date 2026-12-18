<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rnxptdbtx.css';
import '../../css/g/g7y7dnbqe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="rnxptdbtx"/><path class="g7y7dnbqe"/><line x1="12" x2="12" y1="7" y2="21"/><line x1="6.79" x2="17.21" y1="15.5" y2="15.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:stool" /></template>
