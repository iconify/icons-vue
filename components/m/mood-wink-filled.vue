<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ywlk0g50p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ywlk0g50p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-wink-filled" /></template>
