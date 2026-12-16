<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/o/oa29y7bly.css';
import '../../css/w/wu-0z5bnu.css';
import '../../css/b/bhmjp9c1u.css';
import '../../css/q/qb8r96btl.css';
import '../../css/v/v1rr_b3ai.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="oa29y7bly wm-k"/><path class="wm-a wu-0z5bnu"/><path class="bhmjp9c1u wm-shadow"/><path class="qb8r96btl wm-k"/><path class="v1rr_b3ai wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:list-collapse-engrave" /></template>
