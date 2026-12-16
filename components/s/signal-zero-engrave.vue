<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/h/husfncb-r.css';
import '../../css/a/anvpnzbjx.css';
import '../../css/z/zpxju1l1l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="husfncb-r"/><path class="anvpnzbjx wm-shadow"/><path class="zpxju1l1l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:signal-zero-engrave" /></template>
