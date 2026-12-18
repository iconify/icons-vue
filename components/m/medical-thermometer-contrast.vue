<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j_gnxebyc.css';
import '../../css/y/y4iexbrvr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j_gnxebyc"/><path class="y4iexbrvr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:medical-thermometer-contrast" /></template>
