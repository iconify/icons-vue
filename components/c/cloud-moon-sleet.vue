<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ic5f75rby.css';
import '../../css/g/guee17bts.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ic5f75rby"/><line x1="13" x2="12" y1="18" y2="21"/><circle class="guee17bts"/><line x1="20.5" x2="19.5" y1="18" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cloud-moon-sleet" /></template>
