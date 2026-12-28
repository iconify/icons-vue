<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oim4ow-2e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oim4ow-2e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:book-open-check" /></template>
