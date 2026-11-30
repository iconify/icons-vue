<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jcroi15wt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jcroi15wt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:interactjs-logo" /></template>
