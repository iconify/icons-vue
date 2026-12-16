<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/p/p9nkdvb-z.css';
import '../../css/a/a5sjycc9u.css';
import '../../css/k/kw3gfbb5w.css';
import '../../css/i/i67jxkbgq.css';
import '../../css/h/hj_thxpeg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="p9nkdvb-z"/><path class="a5sjycc9u wm-k"/><path class="kw3gfbb5w wm-a"/><path class="i67jxkbgq wm-k"/><path class="hj_thxpeg wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:castle-sketch" /></template>
