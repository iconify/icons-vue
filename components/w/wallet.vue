<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/s/s41ygmbfn.css';
import '../../css/t/t75m8ybjs.css';
import '../../css/r/rhn29xbjh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="s41ygmbfn"/><path class="t75m8ybjs"/><path class="rhn29xbjh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:wallet" /></template>
