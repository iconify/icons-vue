<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lqlx9abjh.css';
import '../../css/r/rszj7dbfm.css';
import '../../css/k/kji2bhbmy.css';
import '../../css/y/ya9quxlal.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="lqlx9abjh"/><circle class="rszj7dbfm"/><circle class="kji2bhbmy"/><path class="ya9quxlal"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:power-supply" /></template>
