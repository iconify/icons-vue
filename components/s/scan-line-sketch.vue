<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/w/we0cscb5s.css';
import '../../css/u/uuemf5b4a.css';
import '../../css/t/tx5lvgbjz.css';
import '../../css/v/v6z8bog0b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="we0cscb5s wm-k"/><path class="uuemf5b4a wm-a"/><path class="tx5lvgbjz wm-k"/><path class="v6z8bog0b wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:scan-line-sketch" /></template>
