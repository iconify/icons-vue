<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m26jjjafv.css';
import '../../css/e/edx5vpb5b.css';
import '../../css/f/fsbgzxbis.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="m26jjjafv"/><line x1="5.6" x2="9" y1="18.4" y2="15"/><line x1="15" x2="18.4" y1="9" y2="5.6"/><circle class="edx5vpb5b"/><circle class="fsbgzxbis"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:anchor-point" /></template>
