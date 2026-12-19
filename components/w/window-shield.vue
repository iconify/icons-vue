<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m6hc6xmyf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m6hc6xmyf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:window-shield" /></template>
