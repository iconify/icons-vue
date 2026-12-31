<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d6dlxebfs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d6dlxebfs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:cloud-bolt-rain" /></template>
