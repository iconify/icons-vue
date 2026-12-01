<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/noc24ebdx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="noc24ebdx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-wink-2-filled" /></template>
