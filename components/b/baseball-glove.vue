<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cn8fx-byi.css';
import '../../css/q/qwqcoub9y.css';
import '../../css/z/zc5z7z92b.css';
import '../../css/p/pcx6iib9a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cn8fx-byi"/><rect class="qwqcoub9y"/><circle class="zc5z7z92b"/><path class="pcx6iib9a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:baseball-glove" /></template>
