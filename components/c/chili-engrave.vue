<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/h/hse6bib3x.css';
import '../../css/q/quh0i9-oh.css';
import '../../css/e/eulq8ccwu.css';
import '../../css/f/fk0on6ptg.css';
import '../../css/g/g1---ctng.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="hse6bib3x wm-k"/><path class="quh0i9-oh wm-a"/><path class="eulq8ccwu wm-shadow"/><path class="fk0on6ptg wm-k"/><path class="g1---ctng wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:chili-engrave" /></template>
