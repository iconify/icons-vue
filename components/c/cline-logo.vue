<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rbj9ncc5b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rbj9ncc5b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cline-logo" /></template>
