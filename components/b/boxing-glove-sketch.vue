<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/z/ziwcqc7vh.css';
import '../../css/x/xf3ue68dn.css';
import '../../css/x/x4fg8gu4x.css';
import '../../css/j/jqbjbyh7a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ziwcqc7vh"/><path class="wm-k xf3ue68dn"/><path class="wm-k x4fg8gu4x"/><path class="jqbjbyh7a wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:boxing-glove-sketch" /></template>
