<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yixb7ubfv.css';
import '../../css/e/evujrrozp.css';
import '../../css/u/uht553bch.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yixb7ubfv"/><line x1="8" x2="3.5" y1="11.5" y2="11.5"/><line x1="3.5" x2="3.5" y1="9" y2="14"/><line x1="6.5" x2="20.5" y1="4.5" y2="4.5"/><line x1="13" x2="13" y1="4.5" y2="8"/><path class="evujrrozp"/><line x1="10" x2="10" y1="16.5" y2="19.5"/><line x1="15.5" x2="15.5" y1="16.5" y2="19.5"/><path class="uht553bch"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:air-ambulance" /></template>
