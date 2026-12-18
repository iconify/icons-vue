<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dqolircih.css';
import '../../css/v/vsk3tmbpj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="dqolircih"/><line x1="12" x2="12" y1="2.75" y2="4"/><line x1="11" x2="6.5" y1="7.75" y2="20.5"/><line x1="13" x2="17.5" y1="7.75" y2="20.5"/><path class="vsk3tmbpj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:drafting-compass" /></template>
