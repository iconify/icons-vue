<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n6amt_bag.css';
import '../../css/q/qndo5pb1f.css';
import '../../css/y/y03fyccpv.css';
import '../../css/t/ttzq18bwt.css';
import '../../css/e/ebzc6hgzr.css';
import '../../css/c/c-46i37-a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="n6amt_bag"/><path class="qndo5pb1f"/><g class="y03fyccpv"><path transform="matrix(1.05374 0 0 1 -11 7)" class="ttzq18bwt"/><path transform="matrix(1.05374 0 0 1 -11 7)" class="ebzc6hgzr"/><path transform="matrix(1.05374 0 0 1 -11 7)" class="c-46i37-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:gb-wls-1x1" /></template>
