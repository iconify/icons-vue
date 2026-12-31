<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jz8kx3vcn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jz8kx3vcn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:users-pause" /></template>
