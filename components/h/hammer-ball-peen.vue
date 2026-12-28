<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u23j1ciae.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u23j1ciae"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:hammer-ball-peen" /></template>
