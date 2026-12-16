<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/z/zz8cv9b4v.css';
import '../../css/g/gc2lzw6dv.css';
import '../../css/q/qd8r6exmq.css';
import '../../css/z/zxmiv_o7q.css';
import '../../css/j/jce7csj1s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k zz8cv9b4v"/><path class="gc2lzw6dv wm-a"/><path class="qd8r6exmq wm-shadow"/><path class="wm-k zxmiv_o7q"/><path class="jce7csj1s wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:flower-2-engrave" /></template>
