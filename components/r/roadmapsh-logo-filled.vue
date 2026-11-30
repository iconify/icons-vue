<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qd01aqbhe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qd01aqbhe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:roadmapsh-logo-filled" /></template>
