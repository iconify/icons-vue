<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hhpmck_cq.css';
import '../../css/x/xw3qx_2ne.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hhpmck_cq"/><line x1="12" x2="12" y1="13.25" y2="20.5"/><line x1="8" x2="16" y1="20.5" y2="20.5"/><circle class="xw3qx_2ne"/><line x1="11.1" x2="15.5" y1="6.9" y2="2.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cocktail" /></template>
