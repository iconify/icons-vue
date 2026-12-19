<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/np1qqqb0e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="np1qqqb0e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:signal-low" /></template>
