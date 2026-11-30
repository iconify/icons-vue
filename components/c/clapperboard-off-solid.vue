<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qr_-pr26i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qr_-pr26i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:clapperboard-off-solid" /></template>
