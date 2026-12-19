<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gy3g6fuls.css';
import '../../css/h/h78l9yg7f.css';
import '../../css/q/q9b3n1ktm.css';
import '../../css/d/djul8m-pv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gy3g6fuls"/><path class="h78l9yg7f"/><path class="q9b3n1ktm"/><path class="djul8m-pv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:document-favorite-broken" /></template>
