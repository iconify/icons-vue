<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jh46kbbib.css';
import '../../css/r/rf9feuc_y.css';
import '../../css/y/yzp7_2b0h.css';
import '../../css/z/zpvdcxyvb.css';
import '../../css/x/x1rjncccd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jh46kbbib"/><line x1="11" x2="11" y1="5" y2="19"/><line x1="11" x2="21.25" y1="12" y2="12"/><circle class="rf9feuc_y"/><circle class="yzp7_2b0h"/><circle class="zpvdcxyvb"/><path class="x1rjncccd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bento-box" /></template>
