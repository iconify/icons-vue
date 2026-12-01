<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kyrw4zbnx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kyrw4zbnx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-annoyed-filled" /></template>
