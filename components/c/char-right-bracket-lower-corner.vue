<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vqo0cp1yt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vqo0cp1yt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-right-bracket-lower-corner" /></template>
