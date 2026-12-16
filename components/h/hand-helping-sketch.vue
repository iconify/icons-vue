<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/e/e3fb8j8qe.css';
import '../../css/g/gnqcu-c3o.css';
import '../../css/h/h8i61acru.css';
import '../../css/b/bxiqlnban.css';
import '../../css/h/hd530qb9b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="e3fb8j8qe"/><path class="gnqcu-c3o wm-k"/><path class="h8i61acru wm-a"/><path class="bxiqlnban wm-k"/><path class="hd530qb9b wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hand-helping-sketch" /></template>
