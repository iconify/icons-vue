<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/n/n2515sb0n.css';
import '../../css/a/a2-hv8b7g.css';
import '../../css/k/k7aam6bux.css';
import '../../css/t/t18hn7bkf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="n2515sb0n wm-k"/><path class="a2-hv8b7g wm-a"/><path class="k7aam6bux wm-k"/><path class="t18hn7bkf wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:pinata-sketch" /></template>
