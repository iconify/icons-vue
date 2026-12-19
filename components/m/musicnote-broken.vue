<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/no1pftbta.css';
import '../../css/g/gnuwisbti.css';
import '../../css/y/y_cu2yvdp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="no1pftbta"/><path class="gnuwisbti"/><path class="y_cu2yvdp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:musicnote-broken" /></template>
