<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qzt9pcbuz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qzt9pcbuz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:esphome-logo-filled" /></template>
