<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xi8p5bqmt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xi8p5bqmt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:airplay-audio" /></template>
