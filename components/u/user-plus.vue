<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kt6cw0hxi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kt6cw0hxi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:user-plus" /></template>
