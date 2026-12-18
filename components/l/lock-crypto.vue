<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g65xvkbzb.css';
import '../../css/x/xhpsq0tmm.css';
import '../../css/v/vspyvacpy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g65xvkbzb"/><path class="xhpsq0tmm"/><path class="vspyvacpy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:lock-crypto" /></template>
