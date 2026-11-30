<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tf2u-obrf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tf2u-obrf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:raspberry-pi-logo" /></template>
