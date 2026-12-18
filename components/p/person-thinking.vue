<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yitct_buo.css';
import '../../css/h/hr_b7zbei.css';
import '../../css/w/w5eydcbfa.css';
import '../../css/v/vtgmssb4h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="yitct_buo"/><path class="hr_b7zbei"/><circle class="w5eydcbfa"/><circle class="vtgmssb4h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:person-thinking" /></template>
