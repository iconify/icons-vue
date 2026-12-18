<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gwi1ib-7m.css';
import '../../css/g/gg8po-npf.css';
import '../../css/s/su_bhqbwy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gwi1ib-7m"/><line x1="4.5" x2="10.5" y1="17.5" y2="17.5"/><line x1="16.75" x2="16.75" y1="3" y2="5.5"/><line x1="13" x2="20.5" y1="5.5" y2="5.5"/><path class="gg8po-npf"/><path class="su_bhqbwy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:translate" /></template>
