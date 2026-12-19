<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vp4yylb5m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vp4yylb5m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:code-circle-bold" /></template>
