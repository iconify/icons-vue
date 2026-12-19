<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i10bpib3j.css';
import '../../css/t/tp3nphlgu.css';
import '../../css/g/gvsuejisy.css';
import '../../css/s/s61bkg_xu.css';
import '../../css/q/qfbiupb_o.css';
import '../../css/e/ea0pf1b6a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i10bpib3j"/><path class="tp3nphlgu"/><path class="gvsuejisy"/><path class="s61bkg_xu"/><path class="qfbiupb_o"/><path class="ea0pf1b6a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:keyboard-open-twotone" /></template>
