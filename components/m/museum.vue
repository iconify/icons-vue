<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/ehl-cjy6u.css';
import '../../css/n/nk6tn3bmk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ehl-cjy6u"/><circle class="nk6tn3bmk"/><line x1="6" x2="6" y1="12.5" y2="17.5"/><line x1="10" x2="10" y1="12.5" y2="17.5"/><line x1="14" x2="14" y1="12.5" y2="17.5"/><line x1="18" x2="18" y1="12.5" y2="17.5"/><line x1="4" x2="20" y1="17.5" y2="17.5"/><line x1="2.75" x2="21.25" y1="21" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:museum" /></template>
