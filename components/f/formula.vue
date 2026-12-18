<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xwt9k9bds.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xwt9k9bds"/><line x1="6" x2="11.5" y1="10" y2="10"/><line x1="14" x2="20" y1="11" y2="19"/><line x1="20" x2="14" y1="11" y2="19"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:formula" /></template>
