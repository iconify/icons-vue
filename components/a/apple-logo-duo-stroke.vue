<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qszk9bb1b.css';
import '../../css/w/w4e-7nruw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qszk9bb1b"/><path class="w4e-7nruw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:apple-logo-duo-stroke" /></template>
