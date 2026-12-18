<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/enmrl_nyj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="enmrl_nyj"/><line x1="7.75" x2="11.75" y1="8" y2="12"/><line x1="11.75" x2="7.75" y1="8" y2="12"/><line x1="18.5" x2="18.5" y1="15" y2="20.5"/><line x1="15.75" x2="21.25" y1="17.75" y2="17.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:variable-plus" /></template>
