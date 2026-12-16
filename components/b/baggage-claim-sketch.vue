<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/u_f57ld8u.css';
import '../../css/y/y51ycf7ke.css';
import '../../css/h/hwioptbpx.css';
import '../../css/j/jdpe5mb2x.css';
import '../../css/b/b54q35byb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="u_f57ld8u"/><path class="wm-k y51ycf7ke"/><path class="hwioptbpx wm-a"/><path class="jdpe5mb2x wm-k"/><path class="b54q35byb wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:baggage-claim-sketch" /></template>
