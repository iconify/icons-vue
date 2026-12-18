<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/quek7ybvd.css';
import '../../css/n/naa3arbyb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="quek7ybvd"/><path class="naa3arbyb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:folder-contrast" /></template>
