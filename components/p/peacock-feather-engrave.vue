<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/y/yasewrboy.css';
import '../../css/b/b2w6kj6mh.css';
import '../../css/z/zjtobrpur.css';
import '../../css/s/szj_0ab5a.css';
import '../../css/j/jw4l_qbmk.css';
import '../../css/t/tpqeedn0p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k yasewrboy"/><path class="b2w6kj6mh wm-shadow"/><path class="wm-k zjtobrpur"/><path class="szj_0ab5a wm-k"/><path class="jw4l_qbmk wm-a"/><path class="tpqeedn0p wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:peacock-feather-engrave" /></template>
