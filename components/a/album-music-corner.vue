<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yin-e6h0z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yin-e6h0z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:album-music-corner" /></template>
