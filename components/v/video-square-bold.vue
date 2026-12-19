<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vewk2n-xo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vewk2n-xo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:video-square-bold" /></template>
