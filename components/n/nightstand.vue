<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yqd2sk42c.css';
import '../../css/n/ncr15lbag.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="yqd2sk42c"/><line x1="5" x2="19" y1="14.5" y2="14.5"/><line x1="11" x2="13" y1="12.25" y2="12.25"/><line x1="11" x2="13" y1="16.75" y2="16.75"/><line x1="6.5" x2="6.5" y1="19" y2="21"/><line x1="17.5" x2="17.5" y1="19" y2="21"/><path class="ncr15lbag"/><line x1="12" x2="12" y1="7.5" y2="10"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:nightstand" /></template>
