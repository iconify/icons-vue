<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hkq0mxb2z.css';
import '../../css/q/qbknfqbkf.css';
import '../../css/i/i2atomrai.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hkq0mxb2z wm-a"/><path class="qbknfqbkf wm-a"/><path class="i2atomrai wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:square-split-horizontal" /></template>
