<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l-y09ccgx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l-y09ccgx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-pause" /></template>
