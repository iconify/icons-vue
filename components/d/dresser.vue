<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qqmm_qkpm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="qqmm_qkpm"/><line x1="3.5" x2="20.5" y1="8.5" y2="8.5"/><line x1="3.5" x2="20.5" y1="14" y2="14"/><line x1="10.5" x2="13.5" y1="5.75" y2="5.75"/><line x1="10.5" x2="13.5" y1="11.25" y2="11.25"/><line x1="10.5" x2="13.5" y1="16.75" y2="16.75"/><line x1="5.5" x2="5.5" y1="19.5" y2="21.25"/><line x1="18.5" x2="18.5" y1="19.5" y2="21.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:dresser" /></template>
