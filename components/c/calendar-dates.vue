<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dkv48acbf.css';
import '../../css/b/bx4wehv7l.css';
import '../../css/q/qcu30kbmv.css';
import '../../css/j/jmvv3kbnk.css';
import '../../css/w/wvzc_p4ki.css';
import '../../css/i/i1g1qkwrt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="bx4wehv7l"/><path class="qcu30kbmv wm-shine"/><path class="jmvv3kbnk wm-k"/><path class="wm-a wvzc_p4ki"/><path class="i1g1qkwrt wm-deco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-kawaii:calendar-dates" /></template>
