<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/h/hr4a_acvp.css';
import '../../css/s/szsy1ybad.css';
import '../../css/a/ackyoobjh.css';
import '../../css/k/kl5ekmbrn.css';
import '../../css/j/j9oy1vl9w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="hr4a_acvp"/><path class="szsy1ybad wm-shadow"/><path class="ackyoobjh"/><path class="kl5ekmbrn"/><path class="j9oy1vl9w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:plumbob-engrave" /></template>
