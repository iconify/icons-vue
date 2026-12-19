<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z4s5nhbek.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z4s5nhbek"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-tall-video" /></template>
