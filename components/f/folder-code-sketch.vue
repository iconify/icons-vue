<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/a/a19f4mbcf.css';
import '../../css/n/n6s7t-hwg.css';
import '../../css/f/fxb8zzboq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="a19f4mbcf"/><path class="n6s7t-hwg wm-k"/><path class="fxb8zzboq wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-code-sketch" /></template>
