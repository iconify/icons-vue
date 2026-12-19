<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/knlxlodrp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="knlxlodrp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:paperclip-2-outline" /></template>
