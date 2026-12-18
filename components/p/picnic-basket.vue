<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/n-tys2zyv.css';
import '../../css/n/n4botwy8v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="n-tys2zyv"/><line x1="3.9" x2="20.1" y1="14" y2="14"/><path class="n4botwy8v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:picnic-basket" /></template>
