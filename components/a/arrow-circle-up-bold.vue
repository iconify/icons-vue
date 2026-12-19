<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/si2oh57xa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="si2oh57xa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-circle-up-bold" /></template>
