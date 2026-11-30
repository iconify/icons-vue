<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s543dk2em.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s543dk2em"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pycharm-logo" /></template>
