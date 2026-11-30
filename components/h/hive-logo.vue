<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fd66qobcx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fd66qobcx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hive-logo" /></template>
