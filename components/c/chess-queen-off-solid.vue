<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nd94-5eua.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nd94-5eua"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:chess-queen-off-solid" /></template>
