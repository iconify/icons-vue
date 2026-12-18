<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bp81tjbhg.css';
import '../../css/j/jt2hffkcr.css';
import '../../css/o/ova3qlp5y.css';
import '../../css/q/qk9wdhg8h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bp81tjbhg"/><circle class="jt2hffkcr"/><circle class="ova3qlp5y"/><path class="qk9wdhg8h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:gpu" /></template>
