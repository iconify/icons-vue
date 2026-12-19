<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vq26xbblg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vq26xbblg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bookmark-check" /></template>
