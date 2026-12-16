<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/w/wvgqsccwc.css';
import '../../css/a/a1r_6jrxb.css';
import '../../css/p/ptnjf0bkj.css';
import '../../css/x/xy60ffb5o.css';
import '../../css/m/mkz5k_bvt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="wm-deco wvgqsccwc"/><path class="a1r_6jrxb wm-deco"/><path class="ptnjf0bkj wm-k"/><path class="wm-a xy60ffb5o"/><path class="mkz5k_bvt wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:trending-up-down-blueprint" /></template>
