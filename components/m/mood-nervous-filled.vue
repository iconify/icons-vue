<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s2c9f4a3y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s2c9f4a3y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-nervous-filled" /></template>
