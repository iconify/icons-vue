<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g9a_q9ski.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g9a_q9ski"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-audio-wave-2" /></template>
