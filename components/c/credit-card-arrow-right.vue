<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g_z_r1b7l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g_z_r1b7l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:credit-card-arrow-right" /></template>
