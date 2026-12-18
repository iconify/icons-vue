<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jvmy4sbju.css';
import '../../css/e/ejxwcs26g.css';
import '../../css/d/d6dgj9bcy.css';
import '../../css/b/bs57nkbkc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jvmy4sbju"/><path class="ejxwcs26g"/><circle class="d6dgj9bcy"/><line x1="7.83" x2="3.5" y1="4.68" y2="8"/><line x1="12.75" x2="12.75" y1="16" y2="20.75"/><path class="bs57nkbkc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:stork" /></template>
