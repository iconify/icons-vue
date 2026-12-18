<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hun2z5r2p.css';
import '../../css/c/cmik47b1j.css';
import '../../css/z/zs9n7mi1e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="hun2z5r2p"/><circle class="cmik47b1j"/><path class="zs9n7mi1e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:couple" /></template>
