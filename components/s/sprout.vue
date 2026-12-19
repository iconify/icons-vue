<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/edx3n5dki.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="edx3n5dki"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sprout" /></template>
