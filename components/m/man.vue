<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/e9-7-8-2z.css';
import '../../css/n/nn-i4z6ob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="e9-7-8-2z"/><path class="nn-i4z6ob"/><line x1="10.25" x2="10.25" y1="15.5" y2="21"/><line x1="13.75" x2="13.75" y1="15.5" y2="21"/><line x1="8.75" x2="6.5" y1="12.25" y2="16"/><line x1="15.25" x2="17.5" y1="12.25" y2="16"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:man" /></template>
