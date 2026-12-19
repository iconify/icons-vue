<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/la6887lre.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="la6887lre"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:dashboard-8" /></template>
