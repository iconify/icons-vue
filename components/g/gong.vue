<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/a227mcb8v.css';
import '../../css/o/oa-yxeczi.css';
import '../../css/m/moc1x2atn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="21" y1="4" y2="4"/><line x1="6.5" x2="3.5" y1="4" y2="20.5"/><line x1="17.5" x2="20.5" y1="4" y2="20.5"/><line x1="9.3" x2="9.3" y1="4" y2="7.4"/><line x1="14.7" x2="14.7" y1="4" y2="7.4"/><circle class="a227mcb8v"/><circle class="oa-yxeczi"/><circle class="moc1x2atn"/><line x1="15.84" x2="14" y1="17.63" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:gong" /></template>
