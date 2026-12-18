<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yf_5hkprd.css';
import '../../css/y/ydmtvjnyw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yf_5hkprd"/><path class="ydmtvjnyw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:phone-contrast" /></template>
