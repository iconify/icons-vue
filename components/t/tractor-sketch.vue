<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/cw60nqfkw.css';
import '../../css/b/bqtaa_a1v.css';
import '../../css/x/xotjt4big.css';
import '../../css/r/r1i6qj3yh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="cw60nqfkw"/><path class="bqtaa_a1v wm-k"/><path class="wm-k xotjt4big"/><path class="r1i6qj3yh wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:tractor-sketch" /></template>
