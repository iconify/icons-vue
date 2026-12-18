<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gb2mbhbgn.css';
import '../../css/u/uqoac3b9m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="gb2mbhbgn"/><path class="uqoac3b9m"/><line x1="7.5" x2="11" y1="15" y2="11.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:battery-saver" /></template>
