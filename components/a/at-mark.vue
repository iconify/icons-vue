<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f2p_x3tze.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f2p_x3tze"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:at-mark" /></template>
