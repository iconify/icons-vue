<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/x/xfjggqb5m.css';
import '../../css/j/jojhi7brw.css';
import '../../css/p/p0hgzqj6w.css';
import '../../css/a/as8w5bc_a.css';
import '../../css/m/mm115ac-t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="xfjggqb5m"/><path class="jojhi7brw wm-k"/><path class="p0hgzqj6w wm-a"/><path class="as8w5bc_a wm-k"/><path class="mm115ac-t wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:bed-double-sketch" /></template>
