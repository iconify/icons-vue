<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ivt6-ilbn.css';
import '../../css/d/dmc53juxy.css';
import '../../css/c/c404t1u9v.css';
import '../../css/k/kcega6bek.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ivt6-ilbn"/><line x1="7" x2="16.75" y1="11" y2="17.75"/><line x1="17" x2="7.25" y1="11" y2="17.75"/><circle class="dmc53juxy"/><circle class="c404t1u9v"/><path class="kcega6bek"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:stretcher" /></template>
