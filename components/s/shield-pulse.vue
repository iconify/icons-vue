<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s5bbut9fi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s5bbut9fi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-pulse" /></template>
