<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/m/m171flb0f.css';
import '../../css/m/mi7u1lf1t.css';
import '../../css/y/ykhwy3i8r.css';
import '../../css/o/opv62mx4i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="m171flb0f wm-k"/><path class="mi7u1lf1t wm-a"/><path class="wm-k ykhwy3i8r"/><path class="opv62mx4i wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:rotate-3d-sketch" /></template>
