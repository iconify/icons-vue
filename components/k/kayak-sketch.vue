<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/b/bw9jujbgh.css';
import '../../css/x/xn8qlgbfs.css';
import '../../css/q/qz7ix6b1n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="bw9jujbgh wm-k"/><path class="wm-k xn8qlgbfs"/><path class="qz7ix6b1n wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:kayak-sketch" /></template>
