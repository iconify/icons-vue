<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wqn74ybpi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wqn74ybpi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:wash-dry-w-filled" /></template>
