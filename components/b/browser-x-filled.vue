<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/armlh6bop.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="armlh6bop"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:browser-x-filled" /></template>
