<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ftk_-lb5k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ftk_-lb5k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-image-big-arrow-up" /></template>
