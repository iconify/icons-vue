<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/j/jfcl9ccvt.css';
import '../../css/a/a1tgkx6ya.css';
import '../../css/x/xu645zjhs.css';
import '../../css/s/s7p-e_bxv.css';
import '../../css/j/johjhxbpo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="jfcl9ccvt wm-k"/><path class="a1tgkx6ya wm-a"/><path class="wm-shadow xu645zjhs"/><path class="s7p-e_bxv wm-a"/><path class="johjhxbpo wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:baggage-claim-engrave" /></template>
