<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ftrg8xuzw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ftrg8xuzw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:copyright-bold" /></template>
