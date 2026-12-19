<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/p/p2q_zgnri.css';
import '../../css/u/u7rgemuxi.css';
import '../../css/b/bh1v72iad.css';
import '../../css/m/mt6ly-f4s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="p2q_zgnri"/><path class="u7rgemuxi"/></g><path class="bh1v72iad"/><path class="mt6ly-f4s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:monero-xmr-duotone" /></template>
