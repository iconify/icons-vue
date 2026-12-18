<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f1kw_rbnv.css';
import '../../css/p/p-0mhjbbi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f1kw_rbnv"/><line x1="10.75" x2="10.75" y1="14" y2="21"/><line x1="17.25" x2="17.25" y1="14" y2="21"/><path class="p-0mhjbbi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:camel" /></template>
