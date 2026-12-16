<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/d/dw98tqbva.css';
import '../../css/l/l3xdw5bjb.css';
import '../../css/r/r94_47bki.css';
import '../../css/p/p4l7j-4sm.css';
import '../../css/s/s3qzejbji.css';
import '../../css/k/koinmfk9a.css';
import '../../css/l/lqp5vjwcv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="dw98tqbva wm-k"/><path class="l3xdw5bjb wm-a"/><path class="r94_47bki wm-shadow"/><path class="p4l7j-4sm wm-k"/><path class="s3qzejbji wm-k"/><path class="koinmfk9a wm-a"/><path class="lqp5vjwcv wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:pinata-engrave" /></template>
