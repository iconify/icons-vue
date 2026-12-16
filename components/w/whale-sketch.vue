<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/x/x90b0bb4x.css';
import '../../css/w/wftd9jbej.css';
import '../../css/i/ihxw8tboz.css';
import '../../css/k/kbaif6bat.css';
import '../../css/o/o9xhewbov.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="x90b0bb4x"/><path class="wftd9jbej wm-k"/><path class="ihxw8tboz wm-k"/><path class="kbaif6bat wm-a"/><path class="o9xhewbov wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:whale-sketch" /></template>
