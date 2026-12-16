<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/j/j2muwcb2f.css';
import '../../css/r/rqq_b4r7v.css';
import '../../css/a/ajbnrkxpp.css';
import '../../css/i/i050mfion.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="j2muwcb2f"/><path class="rqq_b4r7v wm-shadow"/><path class="ajbnrkxpp"/><path class="i050mfion wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:worm-engrave" /></template>
