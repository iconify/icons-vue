<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ivk4p7bwa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ivk4p7bwa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:airbrake-logo" /></template>
