<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hn8eh6beh.css';
import '../../css/v/vk37neypm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hn8eh6beh"/><path class="vk37neypm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pencil-edit-duo-solid" /></template>
