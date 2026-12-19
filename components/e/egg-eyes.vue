<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/arou7qway.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="arou7qway"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:egg-eyes" /></template>
