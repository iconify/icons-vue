<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sacyeac1e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sacyeac1e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:user-round-search" /></template>
