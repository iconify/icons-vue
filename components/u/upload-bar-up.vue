<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q89nd3b_y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q89nd3b_y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:upload-bar-up" /></template>
