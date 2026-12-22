<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p2r6wxb8i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p2r6wxb8i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:egg-crack-filled" /></template>
