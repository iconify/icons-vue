<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/s/slrjeub7o.css';
import '../../css/i/iv5499baw.css';
import '../../css/v/v5jdyxbhx.css';
import '../../css/d/d9068bb3u.css';
import '../../css/x/xhl_hbctp.css';
import '../../css/q/q7owavo8u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="slrjeub7o wm-deco"/><path class="iv5499baw wm-deco"/><path class="v5jdyxbhx wm-deco"/><path class="d9068bb3u wm-k"/><path class="wm-a xhl_hbctp"/><path class="q7owavo8u wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:chart-waterfall-blueprint" /></template>
