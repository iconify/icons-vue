<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vt8ovdbwy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vt8ovdbwy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:video-circle-bold" /></template>
