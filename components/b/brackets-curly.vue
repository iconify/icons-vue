<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vhyz6pb_e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vhyz6pb_e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brackets-curly" /></template>
