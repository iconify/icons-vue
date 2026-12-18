<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o5iaksbvi.css';
import '../../css/i/isyldtbpa.css';
import '../../css/t/tz8sn1b1o.css';
import '../../css/m/mwe-9d8rn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="o5iaksbvi"/><rect class="isyldtbpa"/><rect class="tz8sn1b1o"/><line x1="12" x2="12" y1="9.75" y2="7.5"/><circle class="mwe-9d8rn"/><line x1="3" x2="21" y1="21" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:stacking-rings" /></template>
