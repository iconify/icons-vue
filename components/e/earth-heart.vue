<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vf26dbcdy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vf26dbcdy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-heart" /></template>
