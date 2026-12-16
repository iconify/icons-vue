<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rdflsrjmm.css';
import '../../css/s/sntxpjb_d.css';
import '../../css/q/q01vpmb_g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rdflsrjmm"/><path class="sntxpjb_d wm-a"/><circle class="q01vpmb_g wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:tornado" /></template>
