<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ila_uvmft.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ila_uvmft"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:users-ai" /></template>
