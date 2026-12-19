<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/frmxtnfmx.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/x7f8rwjla.css';
import '../../css/d/dikj348wq.css';
import '../../css/v/vrznc97gk.css';
import '../../css/s/s84fmxu4z.css';
import '../../css/e/edfovtbvg.css';
import '../../css/a/ais5cr3rh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="frmxtnfmx secondary"/><g class="dt0cm9dhy primary"><path class="x7f8rwjla"/><path class="dikj348wq"/><path class="vrznc97gk"/><path class="s84fmxu4z"/><path class="edfovtbvg"/><path class="ais5cr3rh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:table-dictionary-duo" /></template>
