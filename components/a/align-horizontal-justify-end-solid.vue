<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m68-p005h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m68-p005h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:align-horizontal-justify-end-solid" /></template>
