<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/o/oi9max_3x.css';
import '../../css/c/czu1habcb.css';
import '../../css/r/r3hbfjbse.css';
import '../../css/l/l6igl7bat.css';
import '../../css/k/kk7w_pb4p.css';
import '../../css/r/r1cc7gbse.css';
import '../../css/w/w869tzl5h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="oi9max_3x wm-k"/><path class="czu1habcb wm-a"/><path class="r3hbfjbse wm-shadow"/><path class="l6igl7bat wm-k"/><path class="kk7w_pb4p wm-a"/><path class="r1cc7gbse wm-k"/><path class="w869tzl5h wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:arrow-right-left-engrave" /></template>
