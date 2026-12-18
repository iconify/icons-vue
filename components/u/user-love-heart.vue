<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u6gqh36uk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u6gqh36uk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:user-love-heart" /></template>
