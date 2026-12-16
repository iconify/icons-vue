<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/p/p579oyafd.css';
import '../../css/o/o4ryabs_c.css';
import '../../css/f/f16z4ohkc.css';
import '../../css/d/dq4rie5_r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="p579oyafd"/><path class="o4ryabs_c wm-a"/><path class="f16z4ohkc wm-k"/><path class="dq4rie5_r wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:peach-sketch" /></template>
