<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/t/thns5xtvf.css';
import '../../css/i/i8ycrbbjm.css';
import '../../css/o/on_at9b6w.css';
import '../../css/c/cw36_6mco.css';
import '../../css/f/fule2z54o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="thns5xtvf wm-k"/><path class="i8ycrbbjm wm-a"/><path class="on_at9b6w wm-shadow"/><path class="cw36_6mco wm-a"/><path class="fule2z54o wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:chart-bubble-engrave" /></template>
