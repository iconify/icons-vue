<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l_brl0b3e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l_brl0b3e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:thumb-down" /></template>
