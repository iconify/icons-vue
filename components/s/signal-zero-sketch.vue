<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/izjeyxbcz.css';
import '../../css/w/w0uc69bon.css';
import '../../css/p/p4y9m-_vh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="izjeyxbcz wm-k"/><path class="w0uc69bon wm-k"/><path class="p4y9m-_vh wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:signal-zero-sketch" /></template>
