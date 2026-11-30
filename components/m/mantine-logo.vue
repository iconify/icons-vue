<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xomob5bck.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xomob5bck"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mantine-logo" /></template>
