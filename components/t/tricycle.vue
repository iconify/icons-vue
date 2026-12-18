<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o81yc9ooc.css';
import '../../css/e/emp_qqbvn.css';
import '../../css/s/saykgikjl.css';
import '../../css/w/wc01qz8oy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="o81yc9ooc"/><circle class="emp_qqbvn"/><circle class="saykgikjl"/><path class="wc01qz8oy"/><line x1="10.5" x2="9.75" y1="15.5" y2="11"/><line x1="8.25" x2="11" y1="11" y2="11"/><line x1="17.25" x2="15.5" y1="16.5" y2="7.5"/><line x1="13.75" x2="16.75" y1="7.5" y2="7.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:tricycle" /></template>
