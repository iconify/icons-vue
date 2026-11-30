<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iy6hq9bqk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iy6hq9bqk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ros-logo-filled" /></template>
