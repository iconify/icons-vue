<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fz8h_tbrr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fz8h_tbrr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-settings" /></template>
