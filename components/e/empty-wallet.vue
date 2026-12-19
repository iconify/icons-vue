<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tcws3kbeu.css';
import '../../css/y/yx-xidzaz.css';
import '../../css/m/m6ci-bbii.css';
import '../../css/v/vg9otabsr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tcws3kbeu"/><path class="yx-xidzaz"/><path class="m6ci-bbii"/><path class="vg9otabsr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:empty-wallet" /></template>
