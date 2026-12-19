<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/e3cjk6bzz.css';
import '../../css/i/ihpn8ek8a.css';
import '../../css/u/uyzfcrbnn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e3cjk6bzz"/><path class="ihpn8ek8a"/><path class="uyzfcrbnn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:login-2-outline" /></template>
