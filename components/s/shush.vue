<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/je_l-3sdq.css';
import '../../css/b/b75zwm9un.css';
import '../../css/l/lzv0xjbga.css';
import '../../css/m/m_r0_ib6g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="je_l-3sdq"/><path class="b75zwm9un"/><circle class="lzv0xjbga"/><circle class="m_r0_ib6g"/><line x1="7.5" x2="8.75" y1="15.75" y2="15.75"/><line x1="15.25" x2="16.5" y1="15.75" y2="15.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:shush" /></template>
