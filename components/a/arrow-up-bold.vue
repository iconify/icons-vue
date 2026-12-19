<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vswmw58ni.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vswmw58ni"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-up-bold" /></template>
