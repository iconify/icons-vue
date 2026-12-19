<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wi7x5pbbt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wi7x5pbbt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:tip-lightning" /></template>
