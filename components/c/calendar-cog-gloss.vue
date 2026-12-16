<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f5t_z2b-u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f5t_z2b-u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:calendar-cog-gloss" /></template>
