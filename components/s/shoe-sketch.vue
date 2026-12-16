<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/r/ralrf3zwf.css';
import '../../css/n/n3t6xqgwk.css';
import '../../css/x/xxc7kpb5g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ralrf3zwf wm-a"/><path class="n3t6xqgwk wm-k"/><path class="wm-a xxc7kpb5g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:shoe-sketch" /></template>
