<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oz58uoblv.css';
import '../../css/b/bndqk3xiy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oz58uoblv"/><path class="bndqk3xiy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:notification-bell-on-contrast" /></template>
