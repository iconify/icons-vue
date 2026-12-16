<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/g/gl_6r--ne.css';
import '../../css/d/dn42g1big.css';
import '../../css/b/bitpf9b8g.css';
import '../../css/l/l1cqytbej.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="gl_6r--ne wm-k"/><path class="dn42g1big wm-k"/><path class="bitpf9b8g wm-k"/><path class="l1cqytbej wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:playground-sketch" /></template>
