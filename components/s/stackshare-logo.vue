<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bmk6fzbaa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bmk6fzbaa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:stackshare-logo" /></template>
