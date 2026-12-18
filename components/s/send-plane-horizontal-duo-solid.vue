<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n6j10ty6m.css';
import '../../css/s/sqh2ljbau.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n6j10ty6m"/><path class="sqh2ljbau"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:send-plane-horizontal-duo-solid" /></template>
