<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/s/smr8di9-a.css';
import '../../css/n/ncl4qmbwp.css';
import '../../css/q/qltg_bkox.css';
import '../../css/n/n__gcxmbj.css';
import '../../css/x/xi9zs1gee.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="smr8di9-a"/><path class="ncl4qmbwp wm-k"/><path class="qltg_bkox wm-a"/><path class="n__gcxmbj wm-k"/><path class="wm-a xi9zs1gee"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:message-circle-warning-sketch" /></template>
