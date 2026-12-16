<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/x/xqyb9gbfi.css';
import '../../css/e/e_gj89n3l.css';
import '../../css/f/f-2qesveh.css';
import '../../css/n/nv04du4nr.css';
import '../../css/o/o5xb2pboj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="xqyb9gbfi"/><path class="e_gj89n3l wm-k"/><path class="f-2qesveh wm-a"/><path class="nv04du4nr wm-k"/><path class="o5xb2pboj wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:calendar-dates-sketch" /></template>
