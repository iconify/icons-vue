<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d74-8rb-n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d74-8rb-n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mixpanel-logo" /></template>
