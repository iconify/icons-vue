<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wq61u6b_z.css';
import '../../css/b/b427wabcl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wq61u6b_z"/><line x1="3" x2="12.75" y1="16" y2="16"/><line x1="17.25" x2="21" y1="16" y2="16"/><circle class="b427wabcl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:audio-balance" /></template>
