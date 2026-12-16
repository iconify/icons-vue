<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x_75g_6df.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x_75g_6df"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="hugeicons:circle-gauge" /></template>
