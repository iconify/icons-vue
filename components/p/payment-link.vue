<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/v_-he28yu.css';
import '../../css/s/sqks6_l1b.css';
import '../../css/d/dlhrvhonc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v_-he28yu"/><line x1="7.73" x2="11.27" y1="11.27" y2="7.73"/><circle class="sqks6_l1b"/><path class="dlhrvhonc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:payment-link" /></template>
