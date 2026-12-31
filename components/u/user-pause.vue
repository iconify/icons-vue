<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j_z0m5g8g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j_z0m5g8g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:user-pause" /></template>
