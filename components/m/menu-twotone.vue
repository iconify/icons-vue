<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/i/ihyt9rbzh.css';
import '../../css/g/gbtlyzbwo.css';
import '../../css/f/fhgx8cc5d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="ihyt9rbzh"/><path class="gbtlyzbwo"/><path class="fhgx8cc5d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:menu-twotone" /></template>
