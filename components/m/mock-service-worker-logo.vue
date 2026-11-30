<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tehclcbji.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tehclcbji"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mock-service-worker-logo" /></template>
