<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gj_u6z0wa.css';
import '../../css/m/m3ih5eh4b.css';
import '../../css/q/qjdf7b4an.css';
import '../../css/j/jpydzubhy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gj_u6z0wa"/><path class="m3ih5eh4b"/><path class="qjdf7b4an"/><path class="jpydzubhy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:clock-broken" /></template>
