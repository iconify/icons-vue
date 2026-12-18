<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/z4_b3cblf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="z4_b3cblf"/><line x1="3.5" x2="20.5" y1="8.25" y2="8.25"/><line x1="9.25" x2="9.25" y1="3" y2="13.5"/><line x1="14.75" x2="14.75" y1="3" y2="13.5"/><line x1="10" x2="14" y1="16.75" y2="20.75"/><line x1="14" x2="10" y1="16.75" y2="20.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:table-row-delete" /></template>
