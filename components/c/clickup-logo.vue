<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wamb9ebrn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wamb9ebrn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clickup-logo" /></template>
