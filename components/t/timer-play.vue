<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f3llew3-z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f3llew3-z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:timer-play" /></template>
