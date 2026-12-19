<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zggie-bju.css';
import '../../css/u/uqw1925ea.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/i/iq8o3jbrz.css';
import '../../css/r/rd4gb0y1p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zggie-bju"/><path class="uqw1925ea"/><g class="n52mgrb1s"><path class="iq8o3jbrz"/><path class="rd4gb0y1p"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:receipt-add-twotone" /></template>
