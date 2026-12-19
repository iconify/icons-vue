<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/la6a39oen.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="la6a39oen"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:knife" /></template>
