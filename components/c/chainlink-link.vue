<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vxwys7-ku.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vxwys7-ku"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:chainlink-link" /></template>
