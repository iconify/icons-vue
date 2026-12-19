<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rno2ddcgo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rno2ddcgo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:media-service" /></template>
