<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pi7iizbfw.css';
import '../../css/x/xgamuhyoh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pi7iizbfw secondary"/><path class="primary xgamuhyoh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:vimeo-duo" /></template>
