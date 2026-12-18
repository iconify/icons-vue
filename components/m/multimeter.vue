<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bxk58dnta.css';
import '../../css/c/c351kabhi.css';
import '../../css/u/uq79wlb_l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="bxk58dnta"/><rect class="c351kabhi"/><circle class="uq79wlb_l"/><line x1="12" x2="13.5" y1="15.5" y2="14"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:multimeter" /></template>
