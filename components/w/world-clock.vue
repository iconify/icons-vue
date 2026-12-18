<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kh6vhqwtp.css';
import '../../css/e/ee6_qlchy.css';
import '../../css/j/jrylrymav.css';
import '../../css/t/t7ell2bge.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kh6vhqwtp"/><path class="ee6_qlchy"/><circle class="jrylrymav"/><path class="t7ell2bge"/><line x1="10.75" x2="21.25" y1="16" y2="16"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:world-clock" /></template>
